# 但以理团契考勤系统 · 网页原型

一个纯前端的团契考勤网页，用来和“Google 表格原生方案”对比使用体验。

## 功能

- **打卡**：按小组列出名单，手机上点名字就算到；可新建聚会；“+ 新朋友”保存后自动打卡。
- **名单**：搜索；按小组、身份、定位、Stage 筛选；自选显示哪些列；点表头排序；点名字编辑。
- **出席表**：人 × 聚会的矩阵，点格子改出席；可按小组、聚会类型、最近 N 次筛选。
- **统计**：平均每场人数、每场人数柱状图、各组出席率、各类聚会平均人数、连续缺席 ≥3 次名单。
- **导入导出**：导出出席表 / 名单 / 出席流水账（CSV，Excel 和 Google 表格可直接打开）和 JSON 完整备份；可导入 JSON 备份，或原 Google 表格“下载为 CSV”的宽表。

## 数据与隐私

- 页面里的示例数据是**随机生成的假名字**，不含任何真实成员信息。
- 导入的数据只保存在当前浏览器的 `localStorage` 里，不会上传。换设备或换浏览器看不到。
- 因此这个版本**不支持多人共享数据**。要多人共用，需要接共享后端（例如 Google 表格 + Apps Script），界面可以沿用。

## 使用

直接用浏览器打开 `index.html`，或者访问 GitHub Pages：https://a-y-qi.github.io/daniel-fellowship-attendance/没有构建步骤，也没有依赖。

## 扩展

小组、身份、定位、Stage、年龄段、聚会类型等选项都在 `index.html` 顶部的 `CONFIG` 里，改那里即可。

## 数据结构

```
people: [{ id, name, cn, group, role, seeker, gender, ageBand, status, stage, poc, friendOf, joined, note }]
events: [{ id, date, type, title }]
att:    { [eventId]: { [personId]: 1 } }
```
