# ousif-adapter-ugv

> OUSIF 无人车（UGV）适配器：低速无人车标准桥接与场景接入。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/calvinusys
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 设备适配器（无人车） |
| 责任 SIG | Adapter SIG / Protocol SIG |
| 许可 | Apache-2.0 |
| 站点场景 | S1 城市巡防、S2 物流配送 |

## 标准依据

- 已发布：T/SSCIA 001-2023《开放式无人系统接口协议指令集（第一阶段）》，第一阶段覆盖低速无人车。
- 统一协议 V1.0 在编，内置新老标准桥接；已发布 T/SZUIA 090-2025《全空间无人体系 术语和定义》。
- 合规口径：定位 ≤5s 上报、断链 ≥1 万条补传、国密存证；未接入存证平台的事故保险不赔。

## 与运行中台的对应

站点 S1「城市治理与治安巡逻」使用 `patrol.start`、`inspection.start`，S2「物流综合配送」使用 `delivery.start`；设备执行回执按运输段保存，物理货物交接与开舱授权需专项适配，不由运输完成推定。

接入可走站点已标记「可运行」的 `ousif-http` / `ousif-ws` / `mqtt5` 通道；厂商私有报文用协议转换工作台配置字段映射（倍率/偏移/单位），验证样例后发布不可变版本，设备绑定固定版本。

## 协议口径（V1.0 草案）

物模型三要素、能力分级 L1–L5（V1.0 到 L4）、六级 Topic 七通道、18 位设备编码（2 位类型 + 4 位厂商 + 12 位序列）。详见 `ousif-protocol-spec`。

## 成熟度与边界

站点提供的软件转换与模拟代理用于协议联调，不代表厂商实机兼容性。真实车辆需登记接口版本、回执测试、旧租约拒绝与本地安全停止证据，并完成现场验证后方可参与受控调度。

## 参与共建

CLA/DCO 双轨；共建任务与工具包见 https://152.136.39.242/ousif/#adapters 和 https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。
