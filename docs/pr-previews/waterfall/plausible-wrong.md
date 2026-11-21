# 一个看似正确却未通过校验的瀑布图

这是一个构造的回归示例，基于已发布的云预算图表。其预留实例节省标签显示 **−36**，末端条形显示 **236**。布局渲染正常，但声明的步进为：

`240 + 64 − 36 + 22 − 52 = 238`

因此末端应为 **238**，而非 **236**。

![渲染出的瀑布图，数字看似合理但实际错误](plausible-wrong.png)

从仓库根目录运行检查：

```sh
python3 scripts/verify-waterfall.py scripts/fixtures/waterfall-plausible-wrong.html
```

它以退出码 1 结束，并给出以下发现：

```text
'FY26 plan' (bar 6): declares 236 but the walk arrives at 238; the running total must conserve
```

[HTML 测试夹具](../../../scripts/fixtures/waterfall-plausible-wrong.html)和[回归测试](../../../scripts/test-verify-waterfall.py)保证该示例可复现。此检查验证图表所声明数字之间的一致性；要将这些数字与预算来源核对，仍需该来源。