# XY 工厂：从开发到国产化一体机的仓库与部署流程规范

> 适用对象：所有参与本项目的开发者与 AI agent。**改代码前先读本文**；动到下表任何一个环节，都要按对应小节把后续步骤做完，否则改动到不了现场。

## 0. 一句话原则

**代码提交 ≠ 现场生效。** 一体机只认 `deploy-kylin` 分支上的**构建产物**，只认**数据包**里的场景。改了什么，就要把对应的“发布”动作做完，并在汇报里写清楚做到了哪一步。

---

## 1. 全景：四条线，各自独立发布

| 改动类型 | 源码在哪 | 怎么发布 | 一体机怎么拿到 |
|---|---|---|---|
| **A. 交付端前端**（大屏页面、业务逻辑） | `dengta-twinProject`（git，`main`） | `publish-kylin.ps1 -Only dengta` → 推送 `deploy-kylin` 分支 | `bash xy.sh upgrade` |
| **B. SDK**（`@twin/web-sdk`） | `threejs-twin-p0`（git） | 改版本号 → `build-web-sdk.mjs` → `npm publish` 到内部源 → 交付端升级依赖 | 随 A 一起（重新构建大屏） |
| **C. 场景包**（场景组模型 + 配置包） | 场景组源码 `xy-versionpackage\xy-source-*`；打包工具 `xy-scene-builder`（**不在 git**） | `xy-scene-builder` 打包 → `release-xy-scene.cjs` 发布到**本机平台** | `pack-data.ps1` 打数据包 → 向日葵传桌面 → `bash xy.sh import-data` |
| **D. 一体机运维脚本 / 控制台** | `dengta-twinProject\tools\deploy\kylin\` | 同 A（`publish-kylin.ps1`） | `bash xy.sh upgrade` |

```mermaid
flowchart LR
  subgraph 开发电脑
    SRC[交付端源码<br/>dengta-twinProject] -->|git commit/push main| MAIN[(main)]
    SDK[SDK 源码<br/>threejs-twin-p0] -->|npm publish| NPM[(内部 npm 源<br/>10.67.8.183:4873)]
    NPM -->|升级依赖| SRC
    SCN[场景组源码] -->|xy-scene-builder| PKG[交付目录<br/>xy-versionpackage/xy-x.y.z]
    PKG -->|release-xy-scene.cjs| PLAT[(本机平台<br/>10.67.8.183:5184)]
    MAIN -->|publish-kylin.ps1| DK[(deploy-kylin 分支)]
    PLAT -->|pack-data.ps1| DATA[数据包<br/>xy-data-日期]
  end
  subgraph 国产化一体机 /opt/xy-twin
    DK -->|bash xy.sh upgrade| APP[程序]
    DATA -->|向日葵 → 桌面<br/>bash xy.sh import-data| DB[本地平台数据]
  end
```

---

## 2. 仓库与目录

| 名称 | 路径 / 地址 | 说明 |
|---|---|---|
| 交付端 | `E:\All_in_wdp\wdpapi_sdk\dengta-twinProject` | 主分支 `main`；功能分支按 `feat/xxx` |
| SDK | `E:\All_in_wdp\wdpapi_sdk\threejs-twin-p0` | 远端 `WebGL-TwinSDK`；本机平台服务也在这里 |
| 一体机产物仓库 | GitHub `WebGL-projects` 的 **`deploy-kylin`** 分支 | **只放构建产物**，由脚本生成，**禁止手改** |
| 场景组源码 | `threejs-twin-research\xy-versionpackage\xy-source-<版本>` | 场景组交付，只读，不改 |
| 场景包交付目录 | `threejs-twin-research\xy-versionpackage\xy-<版本>` | 打包工具产出（models/、scene-packages/、scene-assets/） |
| 场景打包工具 | `threejs-twin-research\xy-scene-builder` | **不在 git**，改动前先备份为 `xy-scene-builder.bak-<日期>` |
| 数据包输出 | `threejs-twin-research\xy-deploy-data-package\xy-data-<日期>` | 传一体机用 |
| 本机平台 | API `http://10.67.8.183:5184/api`，账号 `admin` / `TWIN_ADMIN_PASSWORD`（默认 admin123） | 场景、交付码、配置包都在这里 |
| 一体机部署目录 | `/opt/xy-twin` | 所有 `bash xy.sh …` 必须在这个目录执行 |

---

## 3. 各类改动的标准流程

### 3.A 交付端前端改动（最常见）

1. 在 `dengta-twinProject` 改代码，本地 `3666`（开发服务）自测。
2. 提交并推送：
   ```powershell
   git add <文件>; git commit -m "说明"; git push
   ```
   提交信息末尾加 `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`。
3. **发布到一体机（不能省）**：
   ```powershell
   powershell -File tools\deploy\kylin\publish-kylin.ps1 -Note "本次改了什么" -Only dengta
   ```
   - 输出 `发布完成：<版本号> · 大屏 <commit>`：确认 commit 是你刚提交的那个；出现 `-未提交` 说明工作区有未提交改动被打进去了，**先处理再发布**。
   - 一体机网络差时加 `-Bundle`，生成 `E:\All_in_wdp\deploy-build\updates\xy-kylin-<版本>.bundle`。
4. 本机 3716 需要同步时：`npx vue-cli-service build`，把 `dist` 镜像到 `outputs\xy-release-1.4.9`，**保留原 `config.json`**。
5. 一体机：`cd /opt/xy-twin && bash xy.sh upgrade`（离线包：`bash xy.sh upgrade desktop`）。

> ⚠️ 典型事故：只做了第 2 步，一体机“检查更新”查不到。一体机读的是 `deploy-kylin`，不是 `main`。

### 3.B SDK 改动

1. `threejs-twin-p0` 新建分支，改 `packages/runtime` 等。
2. 升版本：`packages/web-sdk/package.json` 的 `version` + `CHANGELOG.md`。
3. 构建并发布：
   ```powershell
   node scripts/build-web-sdk.mjs
   cd packages\web-sdk; npm publish --registry http://10.67.8.183:4873/
   ```
4. 提交、推送 SDK 仓库。
5. 交付端升级依赖：`npm install @twin/web-sdk@<新版本> --save-exact`，提交 `package.json` / `package-lock.json`。
6. 按 **3.A 第 3 步** 发布一体机（SDK 是打进大屏里的）。

### 3.C 场景包（场景组交付新版本）

1. 场景组源码放到 `xy-versionpackage\xy-source-<版本>`，**不改他们的代码**。
2. 打包（版本号场景组常忘改，用 `--version` 指定）：
   ```powershell
   cd threejs-twin-research\xy-scene-builder
   node tools/xy.mjs source ..\xy-versionpackage\xy-source-<版本> ..\xy-versionpackage\xy-<版本> --version=<版本>
   ```
   - 同版本重打：先删 `xy-<版本>\scene-packages`。
   - 产物里的 `scene-assets/`（软管缓存等大文件）要复制到交付端 `public\xy\scene-assets\`（已 gitignore，随大屏打包）。
3. **先发测试场景**，不要直接覆盖正式：
   ```powershell
   $env:XY_PLATFORM_USER='admin'; $env:XY_PLATFORM_PASSWORD='admin123'
   node scripts/release-xy-scene.cjs <交付目录> http://10.67.8.183:5184/api --scene xy-factory-<版本简写>
   ```
   首次发布的测试场景需要生成交付码（`POST /api/scenes/<id>/delivery-codes`）。
4. 测试地址：`#/xy-factory?xyDeliveryCode=<交付码>&xySceneId=<测试场景id>`。
5. 验收通过、**用户确认后**再发布到正式场景（去掉 `--scene`）。
6. 一体机要拿到场景：见 **3.E 数据包**。

### 3.D 一体机运维脚本 / 控制台入口

- 改 `tools\deploy\kylin\` 下的 `xy.sh`、`services.kylin.json`（5099 控制台入口）、运维手册等。
- 提交后按 **3.A 第 3 步** 发布，一体机 `upgrade` 生效。
- 运维手册有用户可见的流程变化时同步更新 `运维手册\运维手册.html`。

### 3.E 数据包（一体机场景数据）

1. 先确认本机平台上的场景状态就是要给现场的状态（正式 / 测试场景分别是哪个版本）。
2. 打包：
   ```powershell
   powershell -File tools\deploy\kylin\pack-data.ps1
   ```
   输出 `xy-data-<日期>`（约 1.9 GB）。
3. 向日葵把**整个文件夹**拖到一体机桌面。
4. 一体机：`cd /opt/xy-twin && bash xy.sh import-data`（自动校验、备份旧数据、导入、重启）。

> ⚠️ 数据包是**本机平台的全量快照**。开发电脑平台的正式场景是什么版本，导入后一体机就是什么版本。**开发电脑与一体机要求不同时**（例如开发电脑正式 1.1.7、一体机正式保持 1.1.6），不要随手重打数据包，先和用户确认。

---

## 4. 环境与端口

| 位置 | 端口 | 内容 |
|---|---|---|
| 开发电脑 | 3666 | 交付端开发服务（`vue-cli-service serve`，当前分支实时） |
| 开发电脑 | 3716 | 构建产物 `outputs\xy-release-1.4.9`（`tools\deploy\xy-server.js`） |
| 开发电脑 | 3717 | 另一套构建产物 `outputs\xy-release-1.4.10-reveal` |
| 开发电脑 | 5184 | 本机平台 API |
| 一体机 | 3716 | 大屏 |
| 一体机 | 5099 | 服务控制台（入口来自 `services.kylin.json`） |
| 一体机 | 5184 / 5186 / 5188 | 平台 API / 编辑器 / 联调台 |

临时测试服务（如 8117）用完要关掉，并在汇报里说明。

---

## 5. 一体机常用命令（均在 `/opt/xy-twin` 下）

| 命令 | 作用 |
|---|---|
| `bash xy.sh upgrade` | 在线更新程序（显示下载进度，超时会提示） |
| `bash xy.sh upgrade desktop` | 用桌面上的离线更新包更新 |
| `bash xy.sh import-data` | 导入桌面上的数据包 |
| `bash xy.sh status` | 服务状态、访问地址 |
| `bash xy.sh rollback` / `versions` | 程序版本回退 / 查看历史 |
| `bash xy.sh backup` / `restore` | 数据备份 / 恢复 |
| `bash xy.sh doctor` | 体检报告 |
| `bash xy.sh logs dengta` | 查看日志 |

终端提示 `bash: xy.sh: 没有那个文件或目录`：没在部署目录，先 `cd /opt/xy-twin`。

---

## 6. 发布前检查清单

- [ ] `git status` 干净；不认识的未提交改动**先问用户**，不要顺手打包或提交别人的改动。
- [ ] 改动在本机 3666（或测试场景）验证过。
- [ ] 交付端 / 运维脚本改动：跑了 `publish-kylin.ps1`，输出的 commit 与预期一致、无 `-未提交`。
- [ ] SDK 改动：版本号已升、已 `npm publish`、交付端依赖已升级。
- [ ] 场景包：先发测试场景，正式场景切换已获用户确认。
- [ ] 数据包：确认本机平台正式 / 测试场景版本与现场要求一致后再打。
- [ ] 汇报里写清：改了什么、发布到哪一步、一体机需要执行什么命令。

## 7. 禁止事项

- 不手改 `deploy-kylin` 分支、不在一体机上改代码。
- 不直接覆盖平台正式场景（未经用户确认）。
- 不修改场景组源码；需要适配时改 `xy-scene-builder` 或交付端。
- 不把 `public/xy/scene-assets/`、`public/xy-scene.local.json`、令牌、密码提交进仓库。
- 不用 `Stop-Process -Name` 等按名称杀进程；按 PID 停止。

## 8. 版本现状（随发布更新本节）

| 环境 | 正式 `xy-factory` | 测试 |
|---|---|---|
| 开发电脑平台 | 1.1.9（场景组 12-01 模型 + SQ7 新时间轴） | `xy-factory-117`（1.1.9，交付码 `TWN-LFPN-8N5S-3VNE`） |
| 一体机 | 1.1.6（数据包 `xy-data-20261130-1020`） | `xy-factory-117`（1.1.7，控制台「1.1.7 测试版」入口） |
| 一体机程序 | `2026.11.30-1754`（大屏 `16b42dd`，web-sdk 0.7.9：修复机械臂骨骼错乱） | |

**场景包 1.1.9**：模型换为 `xy-1.1.8-updatesource`（原 runtime 备份在各模型 `source\pre-20261201-119\`）；SQ7 主时间轴加入 `assets\SequencerTimeline\SQ_7_chanpinzuzhuang2.timeline.20261201T010000000000Z.json`，并按新 L_Prop 重编 `playback.json`（C 8.30 s、D 6.63 s、F 19.83 s，旧版备份同目录）。新 L_Prop 已无 JXB_E3，只剩 E2（加载时 1 条“JXB_E3 缺失”警告，属预期）。

**场景包 1.1.8 说明**（开发电脑已发布，一体机未更新）：
- 模型来自 `xy-versionpackage\1.1.7-newmodels\optimized`，已替换场景组源码 `xy-source-1.1.7\assets\models\*\runtime\`（原文件备份在各模型 `source\pre-20261130-newmodels\`）；新增 `models/L_Plant.glb`（实体 `xy-plant`，交付端工具栏“植被显隐”）。
- 新模型挪动了节点，场景组源码未跟上，构建时由 `xy-scene-builder\tools\source-patches.mjs` 适配（找不到原文时构建报错）。
- 性能 P0（场景组 `docs/2026-11-30-performance-assessment.md`）：SDK 0.7.11 阴影限频 10 Hz；配置包 `createIndoorCulling`：楼体封闭时 L_shinei / L_Prop / L_Mesh 楼内物体不投影、半径 < 1 m 不投影，相机在楼外时楼内物体不渲染；有动画的节点、跟随运镜、拆楼/楼层打开时不受影响。`?cull=0` 关闭。
