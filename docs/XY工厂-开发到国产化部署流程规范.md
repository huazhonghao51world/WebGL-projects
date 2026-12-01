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
| 开发电脑平台 | 1.1.18（场景组 12-01 18:00 L_Prop / L_shinei + 12-01 产线时间轴 + cube 顺时针 90° + 室内不投影 + 管道流光（A2 反向、白色、内外一致）+ 包装入库 B 臂与 XZ3 挂吸盘 + 软管修复 + 装配工位显隐） | `xy-factory-117`（1.1.18，交付码 `TWN-LFPN-8N5S-3VNE`） |
| 开发电脑 3716 | 大屏 `bc3e9ad` + 工作区全部未提交改动（右键屏蔽、干燥机热成像、台账设备修复、产线播放隐藏建筑标签、消防设施聚焦、视频自动重连、标签命中区、设备列表聚焦、分项用电镜头、2 号研发楼镜头、室内阴影默认关），12-01 构建 `app.5cc6382b.js`；上一版备份 `outputs\xy-release-1.4.9.bak-20261201-shadow`，更早 `…-r2view`、`…-meter`、`…-fire`、`…-devices`、`…-thermal`、`…-rclick`、`…-1340` | |
| 一体机 | 1.1.6（数据包 `xy-data-20261130-1020`） | `xy-factory-117`（1.1.7，控制台「1.1.7 测试版」入口） |
| 一体机程序 | `2026.11.30-1754`（大屏 `16b42dd`，web-sdk 0.7.9：修复机械臂骨骼错乱） | |

**监控视频：一体机去掉网上演示视频，统一用公司内部摄像头**（2026-12-01，未提交，3716 未同步，一体机未发布）：规避素材版权。
- 一体机：`tools/deploy/kylin/xy-cameras.kylin.yml`（新增，内容同开发环境 `tools/rtsp/xy-cameras.yml`：前台摄像头 `10.67.15.4` 经 ffmpeg 转 H.264，13 路共用）由 `publish-kylin.ps1` 打包为 `app/video/xy-cameras.yml`；不再打包 `videos/*.mp4` 和 demo 配置（打包时清空 `app/video`）。`xy.sh` 去掉 demo/live 模式：`local/xy-cameras.yml` 优先，否则用 `app/video/xy-cameras.yml`；`bash xy.sh camera` 只查看，旧参数 demo/live 提示已取消。运维手册 12.3 / 12.4 / 故障排查同步修改。
- 交付端 `src/views/xy_factory/video.vue`：连不上时不再显示报错和“重试”按钮，保持“正在连接视频流…”，每轮失败后 15 s 自动重连。3666 实测：cam1 正常出画面（WebRTC）；不存在的路径一直显示加载中、无报错文字，约 50 s 后自动重连一次（HLS 自身重试约 35 s + 15 s）。
- 开发环境 `tools/rtsp/` 的演示素材（`videos/`、`xy-cameras.demo.yml`、`start-xy-cameras-demo.bat`）仍在仓库，仅本地用，不再进一体机包。

**交付端：2 号研发楼聚焦镜头**（2026-12-01，未提交，3716 已同步，一体机未发布）：`sceneAdapter.js` 新增 `BUILDING_VIEWS`，`focus()` 不选楼层时对 `research-2` 使用现场取景坐标（position `[107.406, 60.465, -124.154]`，target `[49.306, 18.514, -74.561]`），其余楼栋仍按默认偏移。3666 实测：点场景 POI、楼栋列表、分项用电“2号研发楼”三个入口相机都精确落到该坐标，1 号研发楼不变。

**交付端：分项用电点击镜头**（2026-12-01，未提交，3716 已同步，一体机未发布）：`dashboardData.js` 的 `meters` 加 `view`（注塑车间、空调与洁净、干燥与供料、组装与打包、立库物流，坐标为现场取景）；`dashboard.vue` 改 emit `meter`，`index.vue` 新增 `locateMeter`：有 view 的按坐标飞并照常拆楼，不弹生产楼 / 库区楼卡片；没有 view 的走原楼栋 POI 镜头。办公研发拆为办公楼 560 / 1 号研发楼 400 / 2 号研发楼 300（合计仍 1260），各自走楼栋 POI 镜头；`deviceOps.js` 节能策略文案仍按三者合计。生活区不变。初版镜头 id 用了中文分项名（`xy-meter-立库物流`），SDK 契约校验要求 ASCII，点击即报 `Contract validation failed`；已改为序号 `xy-meter-<n>`。3666 实测 9 项点击均无报错：前 5 项镜头位置与给定坐标一致且不弹卡片，办公楼 / 1、2 号研发楼 / 生活区走楼栋镜头并弹对应楼栋卡片。

**交付端：消防设施（消火栓 / 声光报警器）点位聚焦对不准**（2026-12-01，未提交，3716 已同步，一体机未发布）：
- 点位拆分：原 `facilityPoints` 用 1.2 m 体素连通聚类，相邻设施并成一个、点位落在两台之间。改为按网格拓扑（顶点焊接 + 三角面连通）拆连通件，再把间距 ≤ 0.15 m 的件合成一台，返回中心与尺寸。
- 机位：原固定“斜上方 (+3.5, +4.5, +4.5)”，贴墙 / 嵌墙设施常被外墙或隔墙挡住。新增 `adapter.facilityView`：以设施薄的一侧为墙面法线，试正对、±45° 斜看两侧，兜底沿墙侧看；退后距离按实测空间（遇墙即止，1.2～3.2 m），从机位向设施中心与四角发射线验证通视，选遮挡最少、距离最合适的一个。玻璃隔断 `Sn_1F_Glass` 在本场景是不透明材质，照常算遮挡。
- 3666 逐个走查（相机到位后从相机向设施中心发射线，第一命中须为设施本身且设施在画面中央）：消火栓 1F 18 / 2F 15、声光报警器 1F 8 / 2F 6，共 47 处全部通过，距离 1.8～3.3 m。1F 报警器 07 正面 0.3 m 处是管架，走沿墙侧看。
- 未改：手动报警按钮、安全出口同样走 `focusFacilityPoint`，会一并受益，但本次没有逐个走查。

**交付端：屏蔽面板右键菜单**（2026-12-01，未提交，3716 已同步，一体机未发布）：`src/main.js` 在 document 上监听 `contextmenu` 只做 `preventDefault`，不阻断冒泡，三维画布的右键旋转 / 右键退出跟随与 SDK 自己的处理照常；输入框（input / textarea / contenteditable）保留右键菜单。

**交付端：干燥机热成像报错**（2026-12-01，未提交，3716 已同步，一体机未发布）：干燥机模型仍在，1.1.8 起场景组把 `SM_XY_SSYTSCSGZJ_1/_2` 合批为 GPU 实例 `SM_XY_SSYTSCSGZJ_01_lowpoly_Instanced_0`（两台位置与台账一致），台账节点名查不到 → `deviceRef` 为 null → SDK `getObject(null)` 抛 `Cannot read properties of null (reading 'entityId')`。`index.vue` `openThermal` 改为节点查不到时以空 Group 为源，由热成像按台账包围盒收集落在设备内的实例网格。同批合批的还有 GZJ-01～03、CSGZJ-01～03（台账节点名同样失效，但不在热成像列表）、ZJXB-C/E（`xy-mesh`）。

**交付端：台账 10 台设备节点失效**（2026-12-01，未提交，3716 已同步，一体机未发布）：
- 干燥机 GZJ-01～03、除湿干燥机 CSGZJ-01～03、三机一体 SSYT-01～02：1.1.8 起合批为 GPU 实例，台账节点名不存在。点设备卡片、定位、聚焦、光框都抛 `Cannot read properties of null (reading 'entityId')`。`sceneAdapter.js` 新增 `deviceObject(id)`（节点查不到返回 null，不抛错），光框 / 聚焦 / 拆解改用它，查不到时回退台账包围盒（台账坐标与实例位置一致）。
- 中转机械臂 ZJXB-C / ZJXB-E：1.1.8 起从 L_Mesh 移到 L_shinei（节点名不变），台账 `entityId` 由 `xy-mesh` 改为 `xy-shinei`（`sceneCatalog.json`，`scripts/build-xy-catalog.cjs` 同步）。拆解恢复（22 个构件）。
- 3666 实测：10 台的卡片 / 定位 / 聚焦 / 光框均无报错，ZJXB-C/E 拆解正常。

**场景包 1.1.18**（2026-12-01，开发电脑正式 + 测试已发布，一体机未更新）：第二批反馈（7 条中的 6 条；第 7 条 2 号研发楼镜头在交付端，见 3716 一行）。改动都在 `xy-scene-builder\tools\`，场景组源码只替换了模型和时间轴导出：
1. **cube 反射顺时针 90°**：`source-patches.mjs` 给四处 cube 采样（`engine/bakedReflection.ts` 金属离线反射、`engine/desertGlass.ts` 注射器 / 注塑玻璃、`l-building/windowReflection.ts` 园区窗、`l-building2/materialEffects.ts` 生产楼玻璃）的世界方向加 `(x,y,z)→(-z,y,x)`（俯视顺时针）。
2. **关闭室内模型阴影**（性能评估 P0-2 / P0-3）：`source-runtime.js` 室内剔除器改为楼栋内物体一律不投影（原先只在楼栋封闭时关），并把有动画的楼内物体（产线零件、AGV、托盘等）也纳入不投影（仍不剔除）；交付端 `perfFlags.js` 的 `indoorShadow`（重新打开 xy-shinei 投影）改为默认关，`?on=indoorShadow` 可恢复。P0-3 室外剔除楼内静态物体原已生效。实测：两栋楼内投影物体只剩楼体外壳（campus-core / exterior）。
3. **注塑管道双面、内外一致**：`source-pipe-flow.js` 半透明管壁材质把 three 的 `faceDirection` 固定为 1（背面不再翻转法线），内外明暗一致；仍为 DoubleSide。
4. **包装入库 XZ3 挂吸盘骨骼**：新增 `source-prop-attach.js`，加载时把 XZ3 挂到 `SM_LK_XMDJQR_06a`，相对变换按场景组给的 UE 值（位置 Z=-49.641237 cm，Yaw=-90°）换算到 glTF，并叠加 XZ3 自身轴心偏移；离线核对拾取时刻与 XZ2 位置差 1 mm、放下时刻与 XZ4 差 3.8 cm。显隐由新显隐表 `SQ_8_dabaoruku2.visibility.20261201T093336759138Z`（4.1–9.13 s 显示）控制。
5. **新 L_Prop + 装配工位新显隐表**（`SQ_7_CPZZ_F.visibility.20261201T095106113556Z`）：新 GLB 中 `SM_XY_ZZXA_BZ1_01` 下原 `SM_XYTP24` 被改成第二个 `SM_XYTP15`（重名），`rebuild-prop-sequencer.mjs` 构建时改回 `SM_XYTP24`。另修复嵌套显隐：UE 显隐只藏 Actor 自身网格，three 会连子树一起藏，导致 `SM_XYTP18` 隐藏后其子 `SM_XYTP22`（57.2 s 应显示）看不到；`sequencerPlayback.ts` 补丁改为“节点有带轨道的子孙时只隐藏自身网格”。实测 F 段：XYTP15/23 → XYTP20/21 → XYTP22/25 按表交替出现。
6. **新 L_shinei**：只有地面标线 `SM_MERGED_BP_SnappyRoad_C_3` 几何微调（多余结构重叠），其余不变。
- 原文件备份：各模型 `source\pre-20261201-1800\`；工具备份 `*.bak-20261201-1800`。
- 3666 实测：序列模式、8 个软管、A2 / F / 包装入库机械臂动作、SQ6 两组流光与 A2 白色双面管壁、XZ3 跟随吸盘均正常；控制台只有已知 JXB_E3 警告。cube 反射方向与阴影的观感需人工确认。

**场景包 1.1.17**（2026-12-01，开发电脑正式 + 测试已发布，一体机未更新）：场景组模型批次 `xy-versionpackage\xy-lastupdate\optimized`（15:46）。5 个文件里 L_Building2、L_Mesh 与现用完全相同；换了 3 个：
- L_Building：节点、几何不变，只换材质（4 个材质加 `_GLB` 后缀；路灯 `SM_ludeng2` 改乳白 `MI_RuBai_YQ_01`；2 号研发楼 `SB` 一槽改 `MI_Heise_YQ_05`；若干材质参数调整）。
- L_shinei：节点不变；`SM_MERGED_BP_SnappyRoad_C_3`（地面标线）几何与位置微调；`BP_XY_ZZXA_ZJ`、`SM_XY_ZZXA_KD_02`、`转盘1` 换材质（删 `M_KD03_01`）。
- L_Prop：节点、动画、骨骼全部不变；只换材质（`MI_XY_ZZXA_YS_07_GLB` → `MI_XY_ZZXA_BZ1_02_GLB` 等 20 处），`SM_XY_ZZXA_YS_5` 简化为单材质；重名 `SM_zhentong51` 仍在（构建改名照旧）。
- 影响评估：代码/补丁/台账不按名字引用被删的材质与节点（脚本核查 0 处）；`groundDepth` 引用的是 `SnappyRoad_C_1`（未动）。L_Prop 重编序列清单，骨骼 / 显隐 / 装配工位新显隐全部保留。原文件备份在各模型 `source\pre-20261201-1546\`。
- 3666 实测：序列模式、6 段时长不变；8 个软管 200；A1、F、包装入库机械臂动作正常；SQ6 两组流光开启、A2 管壁白色双面；控制台只有已知的 JXB_E3 缺失警告。

**场景包 1.1.16**（2026-12-01，开发电脑正式 + 测试已发布，一体机未更新）：场景组更新 `SQ_7_CPZZ_F.visibility.20261201T062437893918Z.json`（装配工位）。原导出里三个箱子轨道都叫 `SM_MERGED_StaticMeshActor_1006`（重名，只有 1 个生效），新导出改为 `_1006` / `_1007` / `_1008`，与模型节点一致；F 显隐由 7 条变 10 条。复制到场景组源码 `assets\SequencerVisibility\` 后用 `rebuild-prop-sequencer.mjs` 重编清单。3666 实测（F 段内绝对时间）：41 s 三个都隐藏 → 50 s 显示 1006 → 55.9 s 换成 1007 → 58.2 s 换成 1008，与 UE 显隐表一致。

**场景包 1.1.15**（2026-12-01，开发电脑正式 + 测试已发布，一体机未更新）：注塑成型反馈。`xy-scene-builder\tools\source-pipe-flow.js` 的 `propPipes` 给 `注塑机A2-管道` 加 `reverse: true`（流光中心线首尾颠倒，流向反过来）和 `skin: 'white'`（播放时管壁换白色、自发光 0.18、透明度 0.32、双面，去掉贴图）；供料管 `SM_BLF_ZYGL_01_BL` 不变。停止后恢复原材质。原文件备份 `source-pipe-flow.js.bak-20261201-a2`。3666 实测：A2 管壁白色双面微发光，粒子沿管道方向全部反向移动。

**场景包 1.1.14**（2026-12-01，开发电脑正式 + 测试已发布）：修复机械臂软管全部不显示（`glob is not a function`）。1.1.11 起给 `l-prop/index.ts` 加了构建补丁后，`xy-scene-builder\tools\source.mjs` 里“套补丁”和“替换软管清单”是两个 onLoad，esbuild 只执行第一个，软管清单没被替换（1.1.11～1.1.13 受影响）。已合并为一个 onLoad。验证：产物中不得出现 `import.meta.glob`，且有 8 个 `hoses/*.hose`。

**场景包 1.1.13**（2026-12-01，开发电脑正式 `xy-factory` + 测试 `xy-factory-117` 已发布，一体机未更新）：模型同 1.1.12。修复包装入库（SQ_8_dabaoruku2）机械臂B 吸附放货动画丢失：Prop 序列编译器把 B 臂 GLB 片段名写死为 `JXB_Anim_23`，1.1.8 起模型里是 `JXB_Anim_22`，且新导出该轨道标签从“机械臂B”变成 JXB，骨骼动画被剔除（1.1.8～1.1.12 都受影响）。`rebuild-prop-sequencer.mjs` 按 GLB 实际片段名与 Actor 编号适配。

**场景包 1.1.12**（2026-12-01，曾发测试场景，已被 1.1.13 取代）：换场景组新 `L_Prop.glb`（`xy-versionpackage\L_Prop.glb`）+ 新产线时间轴（`xy-versionpackage\产线动画时间轴`，UE 导出 20261201T0331）。
- 模型差异只在组装线 A（SQ_7 C/D/E/F 用到的针筒、托盘、夹子等节点重组；材质 `MI_XY_ZZXA_BZ1_06_GLB` 改名去掉 `_GLB`）。交付端、场景组代码都不按名字引用这些节点，只有 Prop 序列清单 `playback.json` 依赖，已重编。
- 新时间轴：SQ_3 起点改为第 324 帧（与 1.1.8 起被裁剪的片段对齐，1.1.11 的 SQ_3 构建补丁自动失效）；SQ3 增加 托盘_SQ3b / 货3b 显隐；SQ_7_CPZZ_A1/A2/B/C/D/F 拍平为单层（不再嵌套 DH_* 子序列）；SQ_7_CPZZ_E 子序列重排；SQ_7_CPZZ_F 两台机械臂轨道互换顺序；SQ_8_dabaoruku2 去掉 3 号机位。
- 重编工具 `xy-scene-builder\tools\rebuild-prop-sequencer.mjs`（不改场景组编译器原文件），适配三处：① 新 GLB 中 `SM_XY_ZZXA_GH1_tec1` 下有两个 `SM_zhentong51`（第二个原名 SM_zhentong86），改名第二个为 `SM_zhentong51_67`（UE StaticMeshActor_67），否则按名查找歧义、显隐失效 —— **需场景组在 UE 里改名**；② 新导出的骨骼轨道缺 `resolved_objects`，按骨骼 Actor 编号补回，否则组装线机械臂全部不动；③ A1 已拍平，改用通用机械臂核验。原模型与清单备份在 `l-prop\source\pre-20261201-prop\`。
- 命令：`node tools\rebuild-prop-sequencer.mjs ..\xy-versionpackage\xy-source-1.1.7 ..\xy-versionpackage\L_Prop.glb ..\xy-versionpackage\产线动画时间轴`，再 `node tools\xy.mjs source … xy-1.1.12 --version=1.1.12`。

**场景包 1.1.11**（2026-12-01，开发电脑正式 + 测试已发布，一体机未更新）：模型同 1.1.9，只换配置包；改动全在 `xy-scene-builder\tools\`，场景组源码未改。
- 管道流光：1.1.8 起供料管改名为 `SM_BLF_ZYGL_01_BL(a)_LowPoly_Instanced_N`（GPU 实例化），旧规则匹配不到，特效不启动。`source-pipe-flow.js` 兼容新旧命名、逐实例挂特效；新增 L_Prop `注塑机A2-管道` 流光（`pipe-flow-a2`）；半透明层（BL、A2 管道）统一双面。
- SQ_6 注塑成型播放时打开 `pipe-flow` + `pipe-flow-a2`、近裁切 0.001，结束恢复（`source-runtime.js`）。
- SQ_3 立库取料：新 L_Prop 片段开头被裁 328 帧（10.933 s，54.2 → 43.3 s），序列清单判 mismatch 剔除 SQ_3，交付端整条产线退回平台片段播放（SQ_6 联动随之失效）。`source-sequencer-fix.js` 构建时把 SQ_3 起点后移 328 帧对齐，产线恢复序列模式。
- 构建：`node tools/xy.mjs source ..\xy-versionpackage\xy-source-1.1.7 ..\xy-versionpackage\xy-1.1.11 --version=1.1.11`（交付目录由 xy-1.1.9 复制）。

**场景包 1.1.9**：模型换为 `xy-1.1.8-updatesource`（原 runtime 备份在各模型 `source\pre-20261201-119\`）；SQ7 主时间轴加入 `assets\SequencerTimeline\SQ_7_chanpinzuzhuang2.timeline.20261201T010000000000Z.json`，并按新 L_Prop 重编 `playback.json`（C 8.30 s、D 6.63 s、F 19.83 s，旧版备份同目录）。新 L_Prop 已无 JXB_E3，只剩 E2（加载时 1 条“JXB_E3 缺失”警告，属预期）。

**场景包 1.1.8 说明**（开发电脑已发布，一体机未更新）：
- 模型来自 `xy-versionpackage\1.1.7-newmodels\optimized`，已替换场景组源码 `xy-source-1.1.7\assets\models\*\runtime\`（原文件备份在各模型 `source\pre-20261130-newmodels\`）；新增 `models/L_Plant.glb`（实体 `xy-plant`，交付端工具栏“植被显隐”）。
- 新模型挪动了节点，场景组源码未跟上，构建时由 `xy-scene-builder\tools\source-patches.mjs` 适配（找不到原文时构建报错）。
- 性能 P0（场景组 `docs/2026-11-30-performance-assessment.md`）：SDK 0.7.11 阴影限频 10 Hz；配置包 `createIndoorCulling`：楼体封闭时 L_shinei / L_Prop / L_Mesh 楼内物体不投影、半径 < 1 m 不投影，相机在楼外时楼内物体不渲染；有动画的节点、跟随运镜、拆楼/楼层打开时不受影响。`?cull=0` 关闭。
