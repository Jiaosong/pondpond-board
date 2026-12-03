# PONDPOND 作战看板

PONDPOND 2027 品牌的 18 周执行看板。

在线地址：https://jiaosong.github.io/pondpond-board/

## 每周怎么更新

只改 **`board-data.js`** 这一个文件：

- `metrics[].cur` —— 当前实际数值
- `weeks: { 1: true, 2: true }` —— 哪些周已完成
- `gates: { g1: "pass" }` —— 门槛状态（`wait` / `pass` / `fail`）
- `done: { 1: [0, 2] }` —— 某周哪几项任务做完了
- `updated` —— 最后更新日期

改完提交，GitHub Pages 约 1 分钟内自动更新，同事刷新页面就能看到。

## 相关文档

- 执行方案：`PONDPOND_2027_网球羊毛运动品牌_Relo对标执行方案.md`
- 作战工作流：`PONDPOND_2027_落地执行方案与作战工作流.md`
- 汇报 PPT：`PONDPOND_2027_从网球出发的羊毛运动品牌.pptx`
