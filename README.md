# ops-lab

Strix Halo (Ryzen AI MAX+ 395, gfx1151) 家用 AI 推理实测 & HIP kernel 实验。持续更新。

## 机器
- CPU/APU: AMD Ryzen AI MAX+ 395 (gfx1151, RDNA 3.5)
- 统一内存: 124 GiB (LPDDR5X, ~256 GB/s)
- 系统: Ubuntu 24.04 / ROCm 7.x

## 基准结果

| 日期 | 模型 | 量化 | 引擎 | pp512 (t/s) | tg128 (t/s) | 内存占用 | 备注 |
|---|---|---|---|---|---|---|---|
| (待填) | | | | | | | |

## 踩坑记录

- (随跑随记)

## 计划
- [ ] llama.cpp gfx1151 首组数据（小模型 × Q4/Q8）
- [ ] MoE 模型在 124 GiB 统一内存上的装载实验
- [ ] HIP kernel 练习（对标 MI250/gfx90a 迁移）

> 数据少、有坑都正常，这是实验流水账不是产品页。issue 里欢迎指错。
