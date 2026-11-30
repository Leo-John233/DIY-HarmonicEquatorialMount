<div align="center">

# DIY 双 25-100 谐波赤道仪

自己画结构、打主控板、改 OnStep 4.24 固件折腾出来的开源谐波赤道仪。整机连纬度座约 2900 元，挂 13 kg 牛反实拍稳定导星 0.4″–0.6″。

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/简体中文-4285F4?style=flat-square&logo=googletranslate&logoColor=white" alt="简体中文"></a>
  <a href="./README_EN.md"><img src="https://img.shields.io/badge/English-555555?style=flat-square&logo=googletranslate&logoColor=white" alt="English"></a>
  <a href="./LICENSE-GPL"><img src="https://img.shields.io/badge/Software-GPL--3.0-blue?style=flat-square" alt="GPL-3.0"></a>
  <a href="./LICENSE-CERN"><img src="https://img.shields.io/badge/Hardware-CERN--OHL--S%20v2-green?style=flat-square" alt="CERN-OHL-S v2"></a>
</p>

<p>
  <a href="#核心参数">核心参数</a> ·
  <a href="#实拍与导星实测">实拍与导星</a> ·
  <a href="#电控与-pcb">电控与 PCB</a> ·
  <a href="#定制固件说明">定制固件</a> ·
  <a href="#机械结构与文件导航">图纸与 BOM</a> ·
  <a href="#开源协议与商用声明">开源声明</a>
</p>

<p>
  <img src="./images/3D-Views/1.png" alt="SolidWorks 3D 装配模型" height="340">
  &nbsp;&nbsp;
  <img src="./images/3D-Views/3.jpg" alt="DIY 谐波赤道仪成品实拍" height="340">
</p>

<sub>左：SolidWorks 3D 装配模型 &nbsp;|&nbsp; 右：成品整机实拍</sub>

</div>

---

## 为什么做这个项目

之前背着 EQ3D 出门拍星实在太沉了，一直想换一台轻巧点的谐波赤道仪。看了一圈市面上的成品，同规格动辄上万，而且软硬件都封得死死的，想按自己的习惯折腾都没法下手。于是干脆自己画结构、设计控制板、改 OnStep 固件，做了这套面向同好的开源方案。

几个主要特点：

- 造价可控：整机算上纬度座约 2900 元，其中 CNC 加工件不到 1800 元
- 相对轻便：不含底座本体约 7.5 kg，装齐鸠尾槽和纬度座约 9.5 kg
- 资料齐全：3D 模型、BOM、PCB Gerber、装配实拍图和改好的固件都在仓库里，普通工具配合少量外协加工就能复刻
- 实拍验证：已完成通电、GoTo、PHD2 闭环导星以及约 13 kg 实际负载的深空实拍，稳定导星总 RMS 通常在 0.4″–0.6″

---

## 核心参数

| 项目 | 参数 |
| :--- | :--- |
| 类型 | 德式赤道仪（GEM） |
| 传动结构 | 42 步进电机（1.8°/步）+ 2GT 同步带（20T / 80T，4:1）+ 25-100 谐波减速器（100:1），总减速比 400:1 |
| 谐波减速器 | 绿的 Leaderdrive LHS-25-100-C-III，兼容同尺寸 25-100 规格 |
| 载重能力 | 设计最大 30 kg（配重）/ 20–25 kg（无配重），目前实拍验证约 13 kg |
| 固件系统 | 深度定制版 OnStep 4.24（基于 MaxESP3，不兼容 OnStepX） |
| 主控与无线 | ESP32-WROOM-32E（16 MB）+ ESP-07S（SmartWebServer），板载 DS3231SN 时钟芯片 |
| 连接方式 | USB-B、Wi-Fi、蓝牙、ST4（RJ12），兼容 ASCOM、INDI、N.I.N.A.、Stellarium、SkySafari |
| 驱动与安全 | RA 轴掉电电磁抱闸；双轴光电原点与限位；跳线切换 TMC5160（SPI）与 TMC2209（STEP/DIR）；12V / 24V 供电 |
| 预计成本 | 约 2900 元（含纬度座） |
| 整机重量 | 本体约 7.5 kg / 含鸠尾槽与纬度座约 9.5 kg |
| 导星实测 | 约 13 kg 负载下，稳态 PHD2 总 RMS 通常在 0.4″–0.6″ |

---

## 外观与内部细节

核心部件用的是二手拆机工业级绿的 25-100 谐波减速器，配合 CNC 铝合金框架、纬度调节座和 PETG-GF/CF 3D 打印保护罩。

<p align="center">
  <img src="./images/3D-Views/5.JPG" alt="赤道仪通电与侧面接口面板" width="48%">
  &nbsp;
  <img src="./images/3D-Views/2.jpg" alt="内部电控仓与步进电机实拍" width="48%">
</p>
<p align="center"><sub>左：通电状态与接口面板（开关、USB-B、ST4、供电口、指示灯） &nbsp;|&nbsp; 右：机身内部电控仓、电机与走线实拍</sub></p>

<p align="center">
  <img src="./images/3D-Views/4.jpg" alt="赤纬法兰与纬度座正面" width="320">
</p>
<p align="center"><sub>赤纬输出法兰、减速器保护罩与纬度调节机构</sub></p>

---

## 实拍与导星实测

下面这张是挂着约 13 kg 器材实拍的 Herschel 36（礁湖星云核心区域）：

<p align="center">
  <img src="./images/Test/Herschel-36.jpg" alt="Herschel 36 实拍图" width="560">
</p>

| 拍摄配置 | 参数 |
| :--- | :--- |
| 主镜 | 全改铁皮桶小黑（150/750 牛反）+ MPCC 彗差校正镜 |
| 主相机 / 导星相机 | Nikon D7000 / ZWO ASI662MC（像元 2.9 μm，导星焦距 200 mm，约 2.99″/px） |
| 实际负载 / 环境 | 约 13 kg / 微风 |
| 导星设置 | PHD2 Guiding 2.6.13（OnStep ASCOM），曝光 0.2 s，完整日志 52 分 45 秒 |

### PHD2 导星数据

| 统计段 | RA RMS | Dec RMS | 总 RMS | 说明 |
| :--- | ---: | ---: | ---: | :--- |
| 稳定导星片段 | 0.43″ | 0.50″ | 0.66″ | PHD2 实时统计截图（约 0.22 px） |
| 52 分 45 秒完整日志 | 0.45″ | 0.82″ | 0.94″ | 包含 Dither、Settling 与少量风扰毛刺 |

几点实测观察：

- 平时稳态导星总 RMS 基本在 0.4″–0.6″，上面实时截图这段是 RA 0.43″、Dec 0.50″、总 0.66″，两轴比较均衡，没看到明显的单轴抖动
- 完整日志拉高到 0.94″ 主要是 Dec 里混进了 Dither、Settling、微风和个别毛刺，RA 全程一直稳在 0.45″
- 挂着 13 kg 全改小黑跑了快一小时没发散也没共振，结构刚性和电控响应足以应付实际深空拍摄
- 0.2 s 短曝光修正快，但也容易吃进视宁度和阵风波动，这个成绩代表当时那套设备和天气下的实际表现，换环境会有差异
- 频域图里标出的 2206.6 s 低频分量（振幅约 0.1″）来自闭环导星日志，混有漂移和 Dither，只用来大概看频率分布，不能直接当成本征周期误差（PE）

<details>
<summary>展开查看 PHD2 导星截图与频域分析（4 张）</summary>

<br>

<p align="center">
  <img src="./images/Test/2026-07-03%20002555.png" alt="PHD2 稳定导星实时截图" width="48%">
  &nbsp;
  <img src="./images/Test/2026-07-03%20133401.png" alt="PHD2 52 分 45 秒完整日志" width="48%">
</p>
<p align="center"><sub>左：PHD2 稳定片段实时统计 &nbsp;|&nbsp; 右：52 分 45 秒完整导星日志</sub></p>

<p align="center">
  <img src="./images/Test/2026-07-03%20153632.png" alt="移除 RA 修正后的漂移校正曲线" width="48%">
  &nbsp;
  <img src="./images/Test/2026-07-03%20153353.png" alt="PHD2 频域分析图" width="48%">
</p>
<p align="center"><sub>左：移除 RA 导星修正后的曲线（仍含漂移与 Dither） &nbsp;|&nbsp; 右：频域分析（不可替代无导星 PE 测试）</sub></p>

</details>

### 当前测试进度

- [x] 主控板通电、串口与无线通信
- [x] OnStep ASCOM 联机、基础 GoTo 与恒星时跟踪
- [x] PHD2 校准、闭环导星、Dither 与 Settling
- [x] 52 分 45 秒连续导星记录与约 13 kg 负载实拍 Herschel 36
- [x] 不同载重与重心下的多夜复测、有无配重对比
- [ ] 关闭导星与 Dither 后的长时间无导星本征周期误差（PE）测试
- [ ] 更多焦距、长曝光与复杂天气下的长期验证

---

## 电控与 PCB

主控板按机身内部尺寸专门定制，基于 MaxESP3 架构：

- **主控与无线**：ESP32-WROOM-32E（16 MB）跑 OnStep 主固件，ESP-07S 跑 SmartWebServer 提供网页控制，同时支持蓝牙和 CP2102GMR USB-B 有线连接
- **时钟与供电**：板载 DS3231SN 高精度时钟（配 CR1220 电池）提供时间与 PPS 信号，支持 12V / 24V 供电，经 TPS5450 降压和 AMS1117 稳压给逻辑电路供电
- **安全外设接口**：预留 RA 轴掉电抱闸（`BRAKE`）、双轴光电原点（`HOME-RA` / `HOME-DEC`）、双轴限位（`LIMIT-RA` / `LIMIT-DEC`）、ST4 接口与回零按键口
- **双模式驱动兼容**：通过板载 `SPI` 跳线可物理切换驱动模式（切换后需重刷对应固件）
  - TMC5160 SPI 模式（推荐）：闭合 SPI 跳线，固件使用 `TMC5160_QUIET`（见 [`Config-5160.h`](./software/Config-5160.h)），免调电位器，软件直调电流与细分（默认 64 跟踪 / 32 GoTo），自动切换 StealthChop 静音与 SpreadCycle 高扭矩
  - TMC2209 独立模式（兼容回退）：断开 SPI 跳线，固件使用 `TMC2209`（见 [`Config-2209.h`](./software/Config-2209.h)），需用万用表与陶瓷螺丝刀手调 VREF 电流，搭配本仓库改版固件同样支持 64 / 32 细分同步切换

[`hardware/PCB/`](./hardware/PCB/) 下提供两版 Gerber，可直接发嘉立创等厂商打板：

- `ONSTEP_Gerber_PCB_2026-06-03.zip`：标准版，插 USB 即可给逻辑电路供电，方便桌面调试刷机
- `ONSTEP_Gerber_PCB_withoutVbusPower_2026-08-02.zip`：去掉了 USB VBUS 供电，完全由主电源供电，避免电脑 USB 与主电源反灌冲突

<p align="center">
  <img src="./images/PCB/PCB-1.jpg" alt="定制主控 PCB 正面" width="48%">
  &nbsp;
  <img src="./images/PCB/PCB-2.jpg" alt="PCB 背面安装 TMC5160 驱动" width="48%">
</p>
<p align="center"><sub>左：PCB 正面布局与外设接口 &nbsp;|&nbsp; 右：PCB 背面安装 TMC5160（SPI 模式）与 CR1220 电池</sub></p>

<p align="center">
  <img src="./images/PCB/PCB-3.jpg" alt="PCB 背面安装 TMC2209 驱动" width="460">
</p>
<p align="center"><sub>PCB 背面兼容安装双路 TMC2209（STEP/DIR 模式）</sub></p>

<details>
<summary>展开查看 PCB 打板、焊接与首次上电注意事项</summary>

1. **上传制板文件**：直接上传对应版本的 Gerber 压缩包，下单前核对板框、孔位和接口开口防止平台自动缩放，如自行改板厚或铜厚需复核外壳间隙与载流能力
2. **核对元件极性**：焊接前对照原理图、BOM 和丝印检查二极管、LED、电解电容、稳压芯片及 ESP 模块方向；CR1220 电池按丝印正极朝外；ESP32 天线附近别用金属遮挡
3. **先矮后高焊接**：先焊贴片阻容、二极管和小芯片，再焊电源、排针排母与按键，最后焊 XH2.54、USB-B、RJ12、DC 座和 XT60；驱动板、ESP 模块和电池等测完短路再装
4. **驱动插反必烧**：驱动插在 PCB 背面，插之前务必逐脚对照丝印上的 `GND`、`VM`、`EN`、`STEP`、`DIR`，不同厂家的 TMC5160 / TMC2209 排布可能不一样，千万别只看外观盲插，更不要带电插拔
5. **限流首次上电**：通电前先用万用表量主电源正负极有无短路，首次上电建议用限流电源且不接驱动、电机和传感器，确认不发烫、电压和通信都正常后，再逐个装驱动并低电流低速试转
6. **核对线序**：`LIMIT-RA/DEC`、`HOME-RA/DEC`、`RA/DEC-XH2.54`、`BRAKE` 与各指示灯均需按原理图确认线序和极性，未确认隔离关系前不要同时接多个主电源口

</details>

> [!WARNING]
> 焊接、插拔驱动、改跳线或接拆电机和传感器线，务必先彻底断开主电源和 USB 供电。

---

## 定制固件说明

> [!IMPORTANT]
> 本项目运行的是深度修改后的 OnStep 4.24（位于 [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/)），**不要刷 OnStepX**。

原版 OnStep 4.24 是通用固件，直接拿来驱动无离合的谐波赤道仪有很多隐患。本地代码针对实际拍星踩过的坑做了 20 项修改：

- **开机先锁住电机，防溜车**：上电立刻使能双轴驱动保持当前姿态（`MOTOR_HOLD_ON_BOOT`），防止镜筒偏重滑落，同时保持跟踪关闭，不假定当前坐标可信
- **没回零不让自动乱跑**：开机或撞限位后统一锁住 GoTo、Sync、Park 和开跟踪（拒绝指令时立刻回复失败，不会让 N.I.N.A. 或 ASCOM 卡到超时），但手动方向键始终可用，方便调姿避险
- **三阶段自动回零 + ST4 一键触发**：按“快速寻找 → 慢速精找 → 走配置偏置角”三步补齐传感器安装偏差；不连电脑时，同时按住 ST4 东/西键 3 秒就能直接触发回零
- **撞限位只锁死危险方向**：触发物理限位立即急停，之后只禁止继续往限位里撞，反方向可以手动退出来，退出停稳 500 ms 后自动解锁
- **TMC2209 双轴同步切细分**：针对 MaxESP3 两轴共用 M0/M1 引脚的问题，改在双轴都走到安全步距时同步切换硬件细分和软件步长，让 TMC2209 也能稳跑 64 细分跟踪 + 32 细分 GoTo

相关文档与模板：

- 编译刷写教程（含 ESP32 16 MB 分区设置与透传刷写 ESP-07S SmartWebServer）：[`software/Firmware_Setup.md`](./software/Firmware_Setup.md)
- 全部 20 项源码改动对照与状态流程图：[`software/README.md`](./software/README.md)
- 参数模板：[`software/Config-5160.h`](./software/Config-5160.h)（默认配置，64 细分下每度步数 `14222.222`）与 [`software/Config-2209.h`](./software/Config-2209.h)

---

## 机械结构与文件导航

机械主体由 CNC 铝合金外壳和纬度座、两台 25-100 谐波减速器、2GT 10 mm 同步带（20T / 80T，80T 惰轮需按图做少量机加工改造）、带尾端电磁抱闸的 RA 双出轴步进电机，以及 PETG-GF/CF 打印的减速器保护罩和传感器支架组成。底座接口可以按习惯适配常见三脚架。

<p align="center">
  <img src="./images/Assembly%20process/DSC%20(5).JPG" alt="2GT 同步带传动与光电传感器" width="48%">
  &nbsp;
  <img src="./images/Assembly%20process/DSC%20(11).JPG" alt="RA 轴步进电机与掉电电磁抱闸" width="48%">
</p>
<p align="center"><sub>左：2GT 4:1 皮带传动与原点/限位光电传感器 &nbsp;|&nbsp; 右：CNC 框架内的 RA 双出轴步进电机与电磁抱闸</sub></p>

完整图文组装步骤请看 [`hardware/Assembly.md`](./hardware/Assembly.md)（含热熔螺母预埋、减速器紧固、皮带调平、传感器接线与内部理线）。

### 仓库文件一览

| 目录 / 文件 | 用途 |
| :--- | :--- |
| [`BOM/`](./BOM/) | 机械件清单 [`MechanicalBOM.xlsx`](./BOM/MechanicalBOM.xlsx)、PCB 物料表 [`BOM_PCB_2026-06-03.xlsx`](./BOM/BOM_PCB_2026-06-03.xlsx) 与网页版 [`BOM_PCB_2026-06-03.html`](./BOM/BOM_PCB_2026-06-03.html) |
| [`hardware/PCB/`](./hardware/PCB/) | 主控板 3D 模型（`OnStep.step`）及两版制板 Gerber 压缩包 |
| [`hardware/STEP/`](./hardware/STEP/) | 全部机械零件与总装的通用 STEP 模型 |
| [`hardware/SW2024/`](./hardware/SW2024/) | SolidWorks 2024 原生零件与装配工程 |
| [`hardware/Assembly.md`](./hardware/Assembly.md) | 机械与电控完整图文组装说明书（英文版见 [`Assembly_EN.md`](./hardware/Assembly_EN.md)） |
| [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/) | 定制版 OnStep 4.24 主控固件源码 |
| [`software/SmartWebServer/`](./software/SmartWebServer/) | ESP-07S Wi-Fi 网页端固件源码 |
| [`software/Firmware_Setup.md`](./software/Firmware_Setup.md) | 编译与刷机指南（英文版见 [`Firmware_Setup_EN.md`](./software/Firmware_Setup_EN.md)） |
| [`software/README.md`](./software/README.md) | 相对原版 OnStep 4.24 的 20 项源码改动详解 |

---

## 开源协议与商用声明

本项目软硬件分别授权：

- 软件部分（固件代码与配置）：[GPL-3.0](./LICENSE-GPL)
- 硬件部分（PCB、原理图与机械 3D 模型）：[CERN-OHL-S v2](./LICENSE-CERN)

欢迎同好复刻、改进和交流，二次发布请注明原作者与项目来源。未经明确许可，禁止用于任何商业生产或售卖。

### 给想拿这套图纸“低价创业”的朋友几句话

开源是给大家自己动手折腾着玩的，非常欢迎同好交流。但如果你抱着“拿开源图低价量产卖钱，顺便把原作者当免费技术顾问”的想法，下面几条先说在前头：

- **不提供免费开厂培训**：开源分享的是设计图纸，不是产线售后。如果连水平轴承在哪、圆弧槽干嘛用、STEP 怎么导入 SolidWorks 都不清楚，建议先补补基础机械常识，作者没义务教工厂怎么装、怎么改
- **自己魔改出 Bug 自己兜底**：把模型随便等比缩放、乱改减速机孔位，改完装不上俯仰机构反过来抱怨原设计难理解、不适配，改坏了请自己 Debug
- **嫌贵就别用，用了别哭穷**：一边觉得方案高级想照抄卖钱，一边嫌比别的方案多花两百块、太麻烦，觉得不划算大可不用
- **商用风险自担**：把开源结构换个壳拿去批量卖，出了侵权、品控或售后纠纷请自己扛，开源不等于免费商用

大家都很忙，自己玩得开心最重要。祝各位商业奇才的“平价赤道仪”大卖，Peace & Love。

想吃瓜的朋友可以顺便看看真实聊天记录：[聊天实录](./images/Chat%20history/readme.md)

---

感谢 Howard Dutton 与 OnStep 社区维护如此出色的开源固件。复刻中如果发现可以优化的机械公差、走线或代码问题，欢迎提 Issue 或 PR 一起完善。
