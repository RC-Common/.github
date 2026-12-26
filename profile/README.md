# RC-Common

RC-Common 是四轮独立转向小车项目的统一代码与文档组织，覆盖 STM32 实时控制、Windows 上位机、Jetson Orin Nano ROS 2 底盘软件、整车资料和实验报告。

> 当前项目仓库均为私有仓库。组织成员登录 GitHub 后可访问源码、实验数据和发布内容。

## 系统架构

```text
Windows Qt 上位机 / Jetson Orin Nano ROS 2 任务层
                    │
             19 字节串口协议
                    │
             STM32F427 实时控制
                    │
    电调与电机 / 转向舵机 / 霍尔测速 / IMU
```

## 核心仓库

| 仓库 | 定位 | 主要内容 |
| --- | --- | --- |
| [RC_Control](https://github.com/RC-Common/RC_Control) | MCU 固件 | STM32F427 四轮与舵机控制、霍尔测速、速度闭环、串口 OTA、Bootloader、板载 IMU 和台架工具。 |
| [Win_RC_Control](https://github.com/RC-Common/Win_RC_Control) | Windows 上位机 | Qt 手动控制、串口诊断、在线参数整定、固件升级、接收机映射和调试遥测曲线。 |
| [mcu_control_orin_ws](https://github.com/RC-Common/mcu_control_orin_ws) | Orin / ROS 2 | 底盘控制节点、串口桥、话题与消息定义、遥控和 IMU 集成、实机测试工具。 |
| [Custom_RC](https://github.com/RC-Common/Custom_RC) | 整车资料 | 机械与电气资料、硬件数据表、另一套 STM32 控制工程及板载 MPU6500 / IST8310 接入资料。 |
| [RC-Website](https://github.com/RC-Common/RC-Website) | 文档与证据中心 | 当前状态、控制接口、速度闭环实验、最低转速、运动测试、OTA、Keil 烧录、ROS 2 和原始测试证据。 |

## 文档入口

- **当前状态**：查看 [RC-Website](https://github.com/RC-Common/RC-Website) 中的当前状态与验证边界。
- **控制与实测**：协议、轮序、转向换算、速度闭环整定、最低可控转速和正反转测试均保留工况与原始数据。
- **固件升级**：包含 Keil 烧录说明、串口 OTA / IAP 流程、Flash 分区、回滚机制和发布版本验证记录。
- **ROS 2 集成**：说明 Orin Nano 环境、节点拓扑、Topic 和物理单位到 MCU 指令的换算。

## 验证约定

- 文档区分代码检查、离线测试、仿真、串口协议反馈和实机测量。
- 舵机“回显角度”是控制指令换算值，不代表实际舵角传感器反馈。
- 实验记录注明日期、工况、固件版本和验证边界，未完成项目不会标记为通过。
- 串口链路或界面显示正常，不等同于落地负载与整车操控已经验收。
