# ops-lab

Strix Halo (Ryzen AI MAX+ 395, gfx1151) 家用 AI 推理实测 & HIP kernel 实验。持续更新。

## 机器
- CPU/APU: AMD Ryzen AI MAX+ 395 (gfx1151, RDNA 3.5)
- 统一内存: 124 GiB (LPDDR5X, ~256 GB/s)
- 系统: Ubuntu 24.04 / ROCm 7.x

## 基准结果

| 日期 | 模型 | 量化 | 引擎+版本 | 后端 | pp512 (t/s) | tg128 (t/s) | 内存占用 | 备注 |
|---|---|---|---|---|---|---|---|
| (待填) | | | | | | | |

## 踩坑记录

- (随跑随记)

## 上游动态（Strix Halo 相关，llama.cpp）

- #25700 open：ROCm/HIP 下 input layer 强制留在 CPU，Strix Halo 掉 ~30% 利用率（Vulkan 无此问题）→ HIP 测试需记录 --n-gpu-layers
- #24066 open：Vulkan 后端 b9460 起性能回归，未修完 → 基准必须记 llama.cpp 版本号
- #21725 open：XDNA(NPU) 后端仍未落地，别等
- #30010 / #25664：linux 7.x 内核 + RADV DeviceLost 一族，395 的 7.1.5 内核注意
- PR #27311：UMA ring buffer 调度器（统一内存专属改进），值得盯

## 计划
- [ ] llama.cpp gfx1151 首组数据（小模型 × Q4/Q8）
- [ ] MoE 模型在 124 GiB 统一内存上的装载实验
- [ ] HIP kernel 练习（对标 MI250/gfx90a 迁移）

> 数据少、有坑都正常，这是实验流水账不是产品页。issue 里欢迎指错。
