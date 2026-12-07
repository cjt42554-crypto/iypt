# IYPT 2027 物理建模与数值模拟

本仓库汇集三个 IYPT 2027 题目的理论、模拟程序、研究记录和实验准备资料。各题目录内的 README 介绍物理模型、程序入口和当前验证范围。

| 题目 | 研究内容 |
| --- | --- |
| [第 5 题 · Y 形摆](05-y-shaped-pendulum/README.md) | 三支柔索、结点与摆球的耦合动力学，以及振动模态与共振 |
| [第 10 题 · 空气涡流](10-air-vortex/README.md) | 旋转磁体驱动的液体旋流、自由表面下凹及空气通道形成 |
| [第 13 题 · 涡流摆](13-vortex-pendulum/README.md) | 圆柱摆与尾流涡脱落的耦合、锁频及稳定性 |

## 获取数据与运行程序

安装 Git LFS 后克隆仓库。第 5 题的部分数值结果通过 Git LFS 获取，程序依赖和运行命令见各题 README。

```bash
git lfs install
git clone https://github.com/cjt42554-crypto/iypt.git
cd iypt
git lfs pull
```

本仓库从三个子项目的合并快照开始。研究记录中引用的合并前提交仅作为历史版本标识。本机主目录路径已匿名化。
