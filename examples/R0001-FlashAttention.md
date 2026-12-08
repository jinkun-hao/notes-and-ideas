# R0001 · FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness

- 类型：论文
- 原始来源：[arXiv 摘要页](https://arxiv.org/abs/2205.14135)
- 阅读版本：[arXiv v2](https://arxiv.org/html/2205.14135v2)
- 作者：Tri Dao、Daniel Y. Fu、Stefano Ermon、Atri Rudra、Christopher Ré
- 发布日期：2022-05-27（arXiv v1），2022-06-23（v2）
- 收录日期：2026-12-08
- 主题标签：attention、GPU、性能评测
- 阅读范围：摘要、§3.1–3.2 方法要点、§4.3 和附录 E 的相关实验设置
- 整理状态：已整理

## 一句话说明

FlashAttention 通过分块和重计算减少 GPU 高带宽显存（HBM）访问，实现内存占用更低的精确 attention。

## 资料要点与证据边界

- §4.3 在单张 A100 40 GB 上比较不同序列长度下的 attention 前向加反向耗时与显存占用；使用 dropout 和 padding mask。图 3 报告在该基准的某些配置下，FlashAttention 相对 PyTorch 实现最高加速约 3 倍。 [图 3](https://arxiv.org/html/2205.14135v2#S4.F3)
- 附录 E 对给定序列长度 `L`，将 padding mask 的长度在 `L−20` 到 `L` 之间均匀随机采样，耗时取 100 次 attention 调用的平均值。这提供了近似等长批次的测试设置。 [附录 E](https://arxiv.org/html/2205.14135v2#A5)
- 复现状态：待复现。当前问题仍需独立测量高度不均匀的批次，以及输入打包和输出恢复计入总耗时后的影响。

## 用户关注与备注

示例提问关注真实变长批次里的总耗时，尤其是跳过填充位置节省的时间能否摊平布局转换的成本。

## 助手分析与可讨论问题

可将同一批有效序列分别走固定长度填充和变长打包两条路径，再改变批内填充比例，观察哪种路径更快。

## 关联

- 相关想法：[I0001 · 变长批次的打包开销](I0001-变长批次的打包开销.md)

## 更新记录

- 2026-12-08：示例先登记论文入口，补读后加入基准设置、证据边界和想法链接。
