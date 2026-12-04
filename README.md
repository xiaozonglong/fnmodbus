# fnmodbus — 多协议采集与物联网网关

面向工控与物联网场景的多协议采集网关软件，可作为 fnOS 应用安装，也支持 Linux 独立部署。

## 功能概览

### 数据采集
- **Modbus RTU / TCP / RTU-over-TCP** 主站采集（串口 RS485/RS232、网口设备）
- 多链路并发：每条链路独立串口 / TCP 连接，支持多设备共用一条总线
- 点表导入（Excel / CSV）与二次运算（派生点位表达式）
- 灵活的采集调度：设备轮询 / 帧队列（轮转 + 逾期优先）、帧间隔节拍控制
- 读分组独立轮询周期：快点位常刷、慢点位低频，不浪费总线带宽

### 对外服务
- **OPC UA 服务端**：地址空间 / 会话 / 读写（SCADA 接入）
- **IEC 61850 MMS 服务端**：建模 / 控制 / 报告
- **Matter 桥**：commissioning / 虚拟设备 / 订阅推送（对接 Home Assistant）
- **MQTT**：上行数据推送 / 下行写值控制（含 MQTT over WebSocket）
- **HTTP API / MCP**：REST 接口与模型上下文协议

### 告警与通知
- 设备掉线 / 上线钉钉机器人告警
- 告警百分比、阈值、按设备 / 点位配置

### 可视化
- 组态大屏（纯静态组态编辑器，图元绑定点位实时刷新）
- 本地屏幕输出（设备信息上屏，支持 USB 小屏）
- 运行状态总览：链路帧距、队列深度、设备在线情况

### 运维与安全
- 账户体系：root / admin / user 三级角色，OTP 二次验证，登录锁定
- Web 终端 / SSH 终端、文件管理（SD/TF 卡浏览）、WebDAV 网盘
- 内网穿透（frpc / npc）、mDNS 与局域网设备发现
- 网页热升级（Ed25519 签名校验）、批量升级、小存储设备免空间脚本升级
- 飞牛统一入口免登接入（插件服务需 root 口令登录）

## 安装

### fnOS（飞牛）
1. 下载对应架构的 `.fpk` 安装包（`arm64` / `amd64`）
2. 应用中心 → 手动安装 → 选择该 `.fpk` 文件

### Linux 独立部署
升级包（`fnmodbus-<版本>-linux-arm5` / `linux-arm64`）可通过内置升级管理或批量升级分发。

## 账户与安全

- 三级角色：root（超级管理员）/ admin（管理员）/ user（只读），admin、user 默认禁用
- 出厂默认口令见产品初始化向导，**首次登录请立即修改**
- 支持 OTP 二次验证、登录失败锁定、会话超时

## 界面预览

- 主站总览：链路 / 设备 / 点位实时数据
- 点表管理：导入、分组、二次运算
- 报文日志：串口 / 网口帧级调试
- 组态编辑器：拖拽图元绑定点位
- 系统设置：网络、升级、备份、账户安全

## 版本

当前发布版本：**1.4.675**（见 [Releases](../../releases)）

## 作者

**踏雪you坑**
- Github: [github.com/xiaozonglong/fnmodbus](https://github.com/xiaozonglong/fnmodbus)
- 邮箱: 330847418@qq.com
- 点击链接加入群聊【fnmodbus交流】：https://qm.qq.com/q/o5ld3NcxUs
<img width="1284" height="2283" alt="qrcode_1796355407602" src="https://github.com/user-attachments/assets/b3199cdc-647d-43ab-9c33-a23a1e6ed296" />

## License

私有项目，保留所有权利。
