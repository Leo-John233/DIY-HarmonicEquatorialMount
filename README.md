<div align="center">

# DIY 双 25-100 谐波赤道仪

一款面向天文摄影爱好者的开源谐波赤道仪，基于定制 MaxESP3 控制板与深度适配的 OnStep 4.24 固件，兼顾便携性、载重能力与高性价比。

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/简体中文-4285F4?style=flat-square&logo=googletranslate&logoColor=white" alt="简体中文"></a>
  <a href="./README_EN.md"><img src="https://img.shields.io/badge/English-555555?style=flat-square&logo=googletranslate&logoColor=white" alt="English"></a>
  <a href="./LICENSE-GPL"><img src="https://img.shields.io/badge/Software-GPL--3.0-blue?style=flat-square" alt="GPL-3.0"></a>
  <a href="./LICENSE-CERN"><img src="https://img.shields.io/badge/Hardware-CERN--OHL--S%20v2-green?style=flat-square" alt="CERN-OHL-S v2"></a>
</p>

<img src="./images/3D-Views/3.jpg" alt="DIY 谐波赤道仪成品外观" width="760">

</div>

---

## 目录导航

- [项目缘起与现状](#项目缘起与现状)
- [核心参数](#核心参数)
- [外观与结构展示](#外观与结构展示)
- [实拍与导星实测](#实拍与导星实测)
- [开源协议与非商用声明](#开源协议与非商用声明)
- [仓库结构与物料清单](#仓库结构与物料清单)
- [电子与控制系统](#电子与控制系统)
- [固件亮点与刷写指南](#固件亮点与刷写指南)
- [机械结构与组装说明](#机械结构与组装说明)

---

## 项目缘起与现状

这个项目最早源于一个很实际的想法：背着笨重的 EQ3D 赤道仪出门拍星实在太累了，很想换一台轻巧、便携的谐波赤道仪。但对比了市面上的成品后发现，同规格设备的售价普遍偏高，扩展空间也比较有限。于是干脆自己画结构、做控制板、改固件，一步步搭出了这套面向 DIY 爱好者的开源方案。

在设计过程中，我主要想解决业余深空摄影里最常见的几个痛点：成品谐波赤道仪价格昂贵、软硬件封闭不便按需定制，以及现有开源方案往往缺少针对无离合谐波结构的安全保护。

这套方案目前有几个比较突出的特点：

- 成本可控：整机预计造价约 2900 元（含纬度座），其中定制 CNC 加工件控制在 1800 元以内。
- 便携紧凑：不含纬度座本体重约 7.5 kg，装齐鸠尾槽与纬度座后整机约 9.5 kg。
- 适合创客复刻：机械图纸、BOM、PCB Gerber、装配图解以及适配好的固件均已开源，普通工具配合少量外协加工即可完成组装。
- 经过实拍验证：已完成通电联机、基础 GoTo、PHD2 闭环导星以及约 13 kg 实际摄影负载下的深空实拍，稳定导星阶段的总 RMS 通常在 0.4″ 至 0.6″ 之间（具体表现会随装配精度、负载分布与观测环境有所波动）。

---

## 核心参数

| 项目 | 规格说明 |
| :--- | :--- |
| 结构类型 | 德式赤道仪（GEM） |
| 传动方案 | 42 步进电机（1.8°/步）+ 2GT 同步带（20T/80T，4:1）+ 25-100 谐波减速器（100:1），总减速比 400:1 |
| 谐波减速器型号 | 绿的（Leaderdrive）LHS-25-100-C-III，兼容同安装尺寸的 25-100 规格减速器 |
| 设计与实测载重 | 设计最大载重 30 kg（建议加配重），无配重设计载重 20 至 25 kg；目前已完成约 13 kg 实际成像负载测试 |
| 控制系统 | 深度适配的 OnStep 4.24 固件（基于定制 MaxESP3 架构，不支持 OnStepX） |
| 主控与无线模块 | ESP32-WROOM-32E（16 MB 闪存）+ ESP-07S（运行 SmartWebServer），板载 DS3231SN 高精度时钟芯片 |
| 通信与接口 | USB-B、Wi-Fi、蓝牙、ST4（RJ12），兼容 ASCOM、INDI、N.I.N.A.、Stellarium、SkySafari 等主流软件 |
| 硬件安全与驱动 | RA 轴掉电电磁抱闸；RA/Dec 双轴光电原点与限位传感器；支持 TMC5160（SPI）与 TMC2209（STEP/DIR）双模式切换；12 V / 24 V 供电输入 |
| 预计成本 | 约 2900 元（含纬度座） |
| 整机重量 | 本体约 7.5 kg；含鸠尾槽与纬度座约 9.5 kg |
| 实测导星表现 | 约 13 kg 负载下，稳定导星阶段 PHD2 总 RMS 通常在 0.4″ 至 0.6″ 之间 |

---

## 外观与结构展示

赤道仪核心采用拆机二手工业级绿的 25-100 谐波减速器，配合 CNC 铝合金机身、纬度调节座和 PETG-GF/CF 3D 打印防护罩，整体结构紧凑且刚性扎实。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/3D-Views/1.png" alt="SolidWorks 整机 3D 装配模型" width="100%">
      <br><sub>整机 3D 装配模型（展示内部电机与控制板布局）</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/3D-Views/4.jpg" alt="赤纬法兰与纬度座正面视图" width="100%">
      <br><sub>赤纬输出法兰、减速器保护罩与纬度调节机构</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./images/3D-Views/5.JPG" alt="赤道仪通电与背面接口面板" width="100%">
      <br><sub>通电状态与侧面接口面板（电源开关、USB-B、ST4、供电与状态灯）</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/3D-Views/2.jpg" alt="机身内部电控仓与步进电机布局" width="100%">
      <br><sub>内部电控仓实拍（定制 PCB、步进电机、同步带与光电传感器）</sub>
    </td>
  </tr>
</table>

---

## 实拍与导星实测

### 深空实拍样片

以下为约 13 kg 实际成像负载下拍摄的 Herschel 36（礁湖星云核心区域）实拍样片：

<div align="center">
  <img src="./images/Test/Herschel-36.jpg" alt="Herschel 36 实拍样片" width="760">
</div>

| 实拍配置项 | 设备与环境 |
| :--- | :--- |
| 主成像镜筒 | 全改铁皮桶小黑（150/750 牛顿反射望远镜），搭配 MPCC 彗差校正镜 |
| 主相机 | Nikon D7000 |
| 导星相机 | ZWO ASI662MC |
| 实际成像负载 | 约 13 kg |
| 现场环境 | 微风 |

### 当前验证进度

- [x] 主控板通电与基础串口/无线通信
- [x] OnStep ASCOM 驱动联机
- [x] 基础 GoTo 指向与恒星时跟踪
- [x] PHD2 校准与闭环导星
- [x] Dither（抖动）与 Settling（稳定恢复）流程
- [x] 约 52 分 45 秒连续导星日志记录
- [x] 约 13 kg 实际成像负载下的 Herschel 36 实拍
- [x] 不同载重与重心位置下的多夜重复测试
- [x] 无配重与带配重状态下的系统对比
- [ ] 关闭导星修正与 Dither 后的长时间本征周期误差测试
- [ ] 更多焦距、长曝光时间与复杂环境下的长期验证

### PHD2 导星测试详情

| 测试参数 | 配置值 |
| :--- | :--- |
| 导星软件 | PHD2 Guiding 2.6.13 |
| 赤道仪连接方式 | OnStep ASCOM |
| 导星相机与像元 | ZWO ASI662MC（像元尺寸 2.9 μm） |
| 导星焦距与比例 | 焦距 200 mm，图像比例约 2.99″/px |
| 导星曝光时间 | 0.2 s |
| 实际负载与环境 | 约 13 kg，微风 |
| 完整记录时长 | 52 分 45 秒 |

| 统计区间 | RA RMS | Dec RMS | 总 RMS | 备注 |
| :--- | ---: | ---: | ---: | :--- |
| 稳定导星片段 | 0.43″ | 0.50″ | 0.66″ | PHD2 实时统计截图 |
| 52 分 45 秒完整记录 | 0.45″ | 0.82″ | 0.94″ | 包含 Dither、Settling 与少量瞬态峰值 |

从实测数据来看，整体表现可以概括为以下几点：

- 稳定阶段双轴较为均衡：稳定片段中 RA RMS 为 0.43″、Dec RMS 为 0.50″，总 RMS 为 0.66″（按 2.99″/px 换算约 0.22 px，其中 RA 约 0.14 px，Dec 约 0.17 px），未出现明显的单轴持续振荡。日常稳定跟踪时的总 RMS 通常在 0.4″ 至 0.6″ 之间。
- 完整日志的偏高主要来自 Dec 瞬态扰动：整段 52 分 45 秒日志中，RA RMS 仍稳定在 0.45″，而 Dec RMS 上升至 0.82″。这部分波动主要由 Dither、Settling、微风和个别瞬时尖峰拉高，并不代表稳态跟踪存在持续 0.82″ 的赤纬误差。
- 13 kg 实测负载下保持稳定：在牛反镜筒、单反相机、MPCC 与导星系统合计约 13 kg 的负载下，未观察到发散或持续机械共振，说明当前结构刚性、传动与电控响应足以支撑实际深空拍摄。
- 0.2 s 短曝光的参考边界：短曝光响应更快，但也更容易受大气视宁度和瞬时阵风影响，因此 0.4″ 至 0.6″ 应理解为该套配置与天气下的实测结果，不宜视为所有场景下的固定指标。
- 频域分析的适用说明：分析中标注的 2206.6 s 低频分量显示振幅约 0.1″，但由于日志来自闭环导星且混有漂移、Dither 与 Settling，该曲线仅可用于观察频率成分，不能直接等同于谐波减速器的本征周期误差。

<details>
<summary>展开查看 PHD2 导星截图与频域分析图表</summary>

<br>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20002555.png" alt="PHD2 稳定导星实时截图" width="100%">
      <br><sub>PHD2 稳定导星实时统计（RA 0.43″ / Dec 0.50″ / 总 0.66″）</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20133401.png" alt="PHD2 52 分 45 秒完整日志" width="100%">
      <br><sub>52 分 45 秒完整导星日志（含 Dither 与 Settling）</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20153632.png" alt="移除 RA 修正后的漂移校正曲线" width="100%">
      <br><sub>移除 RA 导星修正后的曲线（仍受漂移、Dither 与 Settling 影响）</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/Test/2026-07-03%20153353.png" alt="PHD2 频域分析图" width="100%">
      <br><sub>频域成分分析（仅供参考，不可替代无导星周期误差实测）</sub>
    </td>
  </tr>
</table>

</details>

---

## 开源协议与非商用声明

本项目按软件与硬件部分分别采用开源协议授权：

- 软件部分（固件代码与配置）：采用 [GNU General Public License v3.0（GPL-3.0）](./LICENSE-GPL) 授权，详情请查阅 `LICENSE-GPL`。
- 硬件部分（PCB、原理图与机械 3D 模型）：采用 [CERN Open Hardware Licence Version 2 - Strongly Reciprocal（CERN-OHL-S v2）](./LICENSE-CERN) 授权，详情请查阅 `LICENSE-CERN`。

欢迎天文同好参考、复刻、二次改进并分享你的成果，引用或衍生发布时请注明原作者与项目来源。未经原作者明确许可，请勿将本设计用于任何商业生产或盈利销售。

### 给打算拿本项目“低价创业”的朋友几句实在话

本着开源精神，我非常欢迎大家自己动手复刻、互相交流、一起折腾着玩。但如果有人抱着“白嫖图纸、低价量产卖钱、顺便把原作者当免费技术顾问”的想法，下面这几件事不妨提前说清楚：

- 本项目不提供免费“开厂培训”。开源分享的是设计资料，不是商业流水线的免费售后。如果连水平轴承在哪、圆弧槽起什么作用、STEP 模型怎么导入 SolidWorks 这类基础问题都需要手把手教，建议先补习基础机械识图与设计知识，作者没有义务替任何工厂解答怎么装、怎么改，更不负责培训产线人员。
- 自行魔改出的问题请自行负责。把模型随意缩放或乱改减速机孔位，改完装不上俯仰机构、装不进零件，反过来抱怨原设计难理解、不适配，实在说不过去。既然自己改了结构，调试和兜底也理应自己完成。
- 嫌成本高可以不用，用了就别来哭穷。一边觉得这套开源方案看起来不错，一边又来吐槽照着做成本涨了两百块、太麻烦。商业核算有商业核算的玩法，觉得贵或麻烦完全可以另选方案，实在没必要拿开源作品赚钱还来找作者吐槽成本。
- 关于商用与合规的友情提醒。把开源结构稍微改个外观就批量生产售卖，不仅违背本项目的开源初衷，也可能带来不必要的侵权与售后纠纷。真打算走商业化，请自己做好技术壁垒、知识产权评估、品控、售后与资金规划，不要出了问题再把原作者拉下水。

大家平时都很忙，自己动手玩得开心就好。祝各位商业奇才的“平价赤道仪”一路顺风，Peace & Love。

感兴趣的朋友也可以顺便围观一下真实聊天记录：[阅读聊天实录](./images/Chat%20history/readme.md)。

---

## 仓库结构与物料清单

### 仓库目录概览

| 目录 / 文件 | 内容说明 |
| :--- | :--- |
| [`BOM/`](./BOM/) | 机械件清单 [`MechanicalBOM.xlsx`](./BOM/MechanicalBOM.xlsx) 与电控 PCB 物料清单 [`BOM_PCB_2026-06-03.xlsx`](./BOM/BOM_PCB_2026-06-03.xlsx)、[`BOM_PCB_2026-06-03.html`](./BOM/BOM_PCB_2026-06-03.html) |
| [`hardware/PCB/`](./hardware/PCB/) | 主控板 3D 模型（`OnStep.step`）及两个版本的制板 Gerber 压缩包 |
| [`hardware/STEP/`](./hardware/STEP/) | 全部机械零件与整机装配的通用 STEP 格式文件 |
| [`hardware/SW2024/`](./hardware/SW2024/) | SolidWorks 2024 原生装配与零件工程文件 |
| [`hardware/Assembly.md`](./hardware/Assembly.md) | 附带实拍步骤图的机械与电控完整组装指南（英文版见 [`Assembly_EN.md`](./hardware/Assembly_EN.md)） |
| [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/) | 针对本谐波赤道仪定制优化后的 OnStep 4.24 主控源码 |
| [`software/SmartWebServer/`](./software/SmartWebServer/) | 适配 ESP-07S 的 SmartWebServer Wi-Fi 网页控制端源码 |
| [`software/Config-5160.h`](./software/Config-5160.h) / [`Config-2209.h`](./software/Config-2209.h) | 分别对应 TMC5160（SPI）与 TMC2209（STEP/DIR）驱动的固件配置模板 |
| [`software/README.md`](./software/README.md) | 本地固件相对原版 OnStep 4.24 的 20 项源码级改动对照与运行流程说明 |
| [`software/Firmware_Setup.md`](./software/Firmware_Setup.md) | Arduino IDE 编译参数、参数计算及 ESP32 透传刷写 ESP-07S 的完整教程（英文版见 [`Firmware_Setup_EN.md`](./software/Firmware_Setup_EN.md)） |

### 物料清单（BOM）与成本参考

完整的机械五金、电机、减速器及电子元器件清单均存放在 [`BOM/`](./BOM/) 目录中：

- 机械部分：[`MechanicalBOM.xlsx`](./BOM/MechanicalBOM.xlsx)
- 电子部分：[`BOM_PCB_2026-06-03.xlsx`](./BOM/BOM_PCB_2026-06-03.xlsx) 与交互式网页清单 [`BOM_PCB_2026-06-03.html`](./BOM/BOM_PCB_2026-06-03.html)

整机预计总成本约 2900 元（含纬度座），其中 CNC 加工铝件低于 1800 元。主体结构高度依赖定制加工，传动核心为两台 25-100 规格工业谐波减速器，底座安装接口可根据个人习惯适配常见天文三脚架。具体费用会随二手减速器行情、电机渠道以及 CNC 加工批次与地区略有浮动。

---

## 电子与控制系统

电控部分围绕紧凑化机身专门设计了一块基于 MaxESP3 架构的定制主控 PCB，主要特性如下：

- 主控与无线通信：采用 ESP32-WROOM-32E（16 MB 闪存）作为主控核心，搭配 ESP-07S 无线模块提供 Wi-Fi 网页与指令通道，并支持 ESP32 蓝牙和 CP2102GMR USB-B 有线通信，可无缝对接 N.I.N.A.、ASCOM、INDI 等软件生态。
- 时钟与电源管理：板载 DS3231SN 高精度时钟芯片（配 CR1220 纽扣电池）提供时间与 PPS 同步信号；供电支持 12 V / 24 V 输入，通过 TPS5450 降压与 AMS1117 稳压为逻辑电路提供稳定电源。
- 完整的安全外设接口：板载 RA 轴掉电抱闸接口（`BRAKE`）、双轴光电原点（`HOME-RA`、`HOME-DEC`）和限位开关接口（`LIMIT-RA`、`LIMIT-DEC`），以及 ST4 导星/手柄接口和独立回零按键接口。
- 两种驱动模式灵活兼容：通过主板上的 `SPI` 跳线可在 SPI 模式与传统 STEP/DIR 模式之间物理切换（切换后需重新刷写对应固件）：
  - TMC5160 SPI 模式（推荐）：闭合 SPI 跳线并在 `Config.h` 中使用 `TMC5160_QUIET`（参考 [`Config-5160.h`](./software/Config-5160.h)）。无需手动拧电位器，固件可直接通过 SPI 设定运行/保持电流、跟踪与 GoTo 细分（默认 64 / 32 细分），并自动在 StealthChop 静音跟踪与 SpreadCycle 高扭矩转向之间切换。
  - TMC2209 独立模式（向下兼容）：断开 SPI 跳线并在 `Config.h` 中配置为 `TMC2209`（参考 [`Config-2209.h`](./software/Config-2209.h)）。需要手动调节驱动板上的 VREF 电位器设定电流；本仓库定制固件已针对 MaxESP3 共享 M0/M1 引脚做了双轴同步切换细分优化，支持 64 细分跟踪与 32 细分 GoTo 稳定切换。

### PCB 版本说明与实拍展示

[`hardware/PCB/`](./hardware/PCB/) 目录下提供了两个 Gerber 制板文件，可直接上传至嘉立创等厂商下单：

- `ONSTEP_Gerber_PCB_2026-06-03.zip`：标准版本，支持 USB 单独给逻辑部分供电，方便桌面调试与刷写固件。
- `ONSTEP_Gerber_PCB_withoutVbusPower_2026-08-02.zip`：移除 USB VBUS 供电版本，仅由主电源给系统供电，适合希望彻底避免电脑 USB 与赤道仪主电源反灌冲突的用户。

<table>
  <tr>
    <td align="center" colspan="2">
      <img src="./images/PCB/PCB-1.jpg" alt="定制主控 PCB 正面布局与接口" width="760">
      <br><sub>主控 PCB 正面：ESP32-WROOM-32E、ESP-07S、DS3231、电源模块及各类传感器/电机/通信接口</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./images/PCB/PCB-2.jpg" alt="PCB 背面安装 TMC5160 驱动模块" width="100%">
      <br><sub>PCB 背面：双路 TMC5160 驱动（SPI 模式）与 CR1220 电池座</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/PCB/PCB-3.jpg" alt="PCB 背面安装 TMC2209 驱动模块" width="100%">
      <br><sub>PCB 背面：兼容安装双路 TMC2209 驱动（STEP/DIR 模式）</sub>
    </td>
  </tr>
</table>

### PCB 制作与焊接装配顺序

1. 提交制板文件：将所需版本的 Gerber 压缩包直接上传至 PCB 厂商。下单前请核对板框尺寸、安装孔和接插件开口，避免平台自动缩放；如果自行修改板厚、铜厚或封装，请同步复核外壳间隙与大电流载流能力。
2. 核对器件与极性：焊接前对照原理图、BOM 和丝印逐一检查器件，重点留意二极管、LED、电解电容、稳压芯片、ESP32 与 ESP-07S 的方向。CR1220 纽扣电池按丝印正极朝外安装；ESP32 天线周边应避免金属遮挡，以免影响无线信号。
3. 按由低到高的顺序焊接：先焊贴片电阻、电容、二极管和小型 IC，再焊电源模块、排针、排母和按键，最后焊 XH2.54 插座、USB-B、RJ12、DC 座与 XT60 等较高器件。TMC 驱动模块、ESP 模块和纽扣电池建议在完成基础短路排查后再装入。
4. 核对驱动模块引脚：驱动器插在 PCB 背面，插入前务必逐脚核对板载丝印与驱动板上的 `GND`、`VM`、`EN`、`STEP`、`DIR` 等引脚定义。不同品牌的 TMC5160 或 TMC2209 布局可能存在差异，切勿仅凭外观判断方向；驱动插反或带电插拔会直接损坏驱动器甚至主控板。
5. 分步完成首次上电：通电前先用万用表测主电源正负极是否短路。首次上电建议使用带限流功能的实验电源，且不要连接电机、传感器和驱动器，先确认无异常发热、各路电压轨正常、USB 与无线通信就绪后，再逐一装入驱动和电机，以低电流、低速验证转向、原点和限位逻辑。
6. 核对接插件线序：`LIMIT-RA`、`LIMIT-DEC`、`HOME-RA`、`HOME-DEC` 对应接入双轴槽型光电传感器；`RA-XH2.54`、`DEC-XH2.54`、`BRAKE` 以及各路 LED 指示灯在接插前均应核对线序与极性。未确认电路隔离关系前，请勿同时接入多个主电源输入口。

> [!WARNING]
> 任何焊接、插拔驱动模块、调整跳线、连接传感器或电机线的操作，都必须在主电源与 USB 供电完全断开后进行。首次上电前请再次复核电源极性、焊点有无连锡、驱动方向以及所有线束顺序。

---

## 固件亮点与刷写指南

> [!IMPORTANT]
> 本项目运行的是定制修改后的 OnStep 4.24 固件（位于 [`software/OnStep4.24-Modified/`](./software/OnStep4.24-Modified/)），请勿直接刷入 OnStepX。

相比原版通用 OnStep 4.24，本仓库代码围绕谐波赤道仪的实际使用痛点做了 20 项针对性改进，重点让每一次自动动作都建立在可靠、安全的机械状态之上：

- 开机电机保持防溜车：谐波赤道仪没有传统离合器，上电后固件会自动使能双轴驱动器以保持当前姿态（`MOTOR_HOLD_ON_BOOT`），避免镜筒失衡滑落，同时保持跟踪关闭、不贸然假定当前坐标可信。
- 独立的位置可信安全锁：开机或触发严重限位后，系统会统一锁定 GoTo、Sync、Park 与开启跟踪（并在拒绝指令时立即反馈，避免 N.I.N.A. / ASCOM 通信超时），同时保留手动方向控制，方便找零与调姿。
- 三阶段自动回零与一键触发：自动 Find Home 按“快速寻找 → 慢速精找 → 可配置双轴零位偏置”三阶段执行，彻底补偿传感器安装偏差；除了上位机触发外，还支持通过 ST4 接口同时长按东/西键超过 3 秒一键启动回零。
- 物理限位方向锁与反向脱困：触发物理限位时记录危险运动方向并立即急停，此后仅禁止继续撞击限位的一侧，允许用户手动向相反方向安全退出，释放并停稳后自动解除方向锁。
- MaxESP3 共享引脚双轴同步细分：针对定制板上 TMC2209 独立模式共用 M0/M1 引脚的特性，固件会在双轴均处于安全步距位置时同步切换硬件细分与软件步长，让 TMC2209 也能稳定实现 64 细分跟踪与 32 细分 GoTo。

详细资料与操作文档：

- 刷写与配置步骤（含 Arduino IDE 16 MB 闪存分区设置、参数换算以及 ESP32 透传刷写 ESP-07S SmartWebServer 的完整命令）：请参阅 [`software/Firmware_Setup.md`](./software/Firmware_Setup.md)
- 全部 20 项固件源码级改动解析与运行状态流程图：请参阅 [`software/README.md`](./software/README.md)
- 可直接参考的配置文件模板：[`software/Config-5160.h`](./software/Config-5160.h)（默认配置，64 细分下 `AXIS1/2_STEPS_PER_DEGREE = 14222.222`）与 [`software/Config-2209.h`](./software/Config-2209.h)

---

## 机械结构与组装说明

机械部分由 CNC 加工铝合金主体与纬度调节座、两台 25-100 谐波减速器、2GT 10 mm 宽同步带（20T/80T 4:1 减速，其中 80T 惰轮需按图纸做简单二次加工）、双出轴 RA 步进电机加电磁掉电抱闸，以及使用 PETG-GF/CF 打印的减速器保护罩和传感器支架组成。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./images/Assembly%20process/DSC%20(5).JPG" alt="2GT 同步带传动与双路槽型光电传感器" width="100%">
      <br><sub>2GT 4:1 同步带传动机构与原点/限位光电传感器安装细节</sub>
    </td>
    <td align="center" width="50%">
      <img src="./images/Assembly%20process/DSC%20(11).JPG" alt="RA 轴步进电机与掉电电磁抱闸实装" width="100%">
      <br><sub>CNC 铝合金框架内的 RA 轴双出轴步进电机与尾端电磁抱闸</sub>
    </td>
  </tr>
</table>

从 3D 打印件热熔螺母预埋、谐波减速器对角紧固、皮带张紧调平、光电传感器接线，到电控仓规范走线与上电自检的完整图文教程，请参阅 [`hardware/Assembly.md`](./hardware/Assembly.md)。

---

## 致谢与交流

感谢 Howard Dutton 及 OnStep 开源社区长期维护如此优秀的天文控制固件。如果你在复刻过程中发现了可以优化的机械公差、电路细节或固件改进思路，欢迎提交 Issue 或 Pull Request 一起完善这个项目。
