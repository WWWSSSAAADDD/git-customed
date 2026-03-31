# GitLens 学习课程大纲

## 课程目标
通过 10 节课，掌握 GitLens 在 VS Code 中的常见使用场景，学会利用 GitLens 快速查看代码历史、作者信息、变更对比、提交详情以及 Git 工作流。

## 课程安排

### 第 1 课：GitLens 与 Git 基础
- 介绍 GitLens 是什么、它作用于 VS Code 的方式
- 区别 Git 本身与 GitLens 插件
- 准备工作：安装 Git、安装 GitLens、打开仓库
- 练习：在 `git learning/source/Hello-World` 中观察 `Source Control` 和 GitLens 面板

### 第 2 课：GitLens 界面与主要面板
- 介绍 GitLens 侧边栏：Repository、Commits、Branches、Search
- 解释 CodeLens、文件头部信息、状态栏显示
- 练习：在一个文件中打开 CodeLens、查看文件顶部 GitLens 信息

### 第 3 课：文件历史 (File History)
- 打开单个文件的 GitLens 历史视图
- 分析每次提交的作者、时间、提交信息
- 练习：查看 `README` 或 `main.cpp` 的历史记录，找到第一次提交内容

### 第 4 课：行历史 (Line History)
- 具体到某一行的变更记录
- `Show Line History` 与 `Blame` 的区别
- 练习：选中一段代码，查看最后修改该行的提交和作者

### 第 5 课：作者信息与代码责任链（Blame / Annotate）
- 介绍 GitLens 的 `Blame` 功能
- 在文件中显示每一行最后修改人、提交时间、提交摘要
- 练习：打开 `GitLens > File Blame`，分析谁负责某段代码

### 第 6 课：提交详情与提交比较
- 进入单个提交详情视图，查看增删改内容
- 使用 `Compare with Previous Revision`、`Compare File with Working Tree`
- 练习：比较两个提交之间的差异并理解变更原因

### 第 7 课：历史搜索与定位提交
- 使用 GitLens 的搜索功能查找提交、作者、关键字
- 如何快速定位某次重要变更
- 练习：查找包含“fix”或“README”关键字的提交

### 第 8 课：分支与合并可视化
- 查看分支列表、当前分支、远程分支状态
- 使用 GitLens 观察分支合并历史和提交图谱
- 练习：检查当前仓库分支结构并识别主分支与开发分支

### 第 9 课：GitLens 设置与个性化配置
- 常见设置项：CodeLens 开启/关闭、历史展示深度、GitLens 主题
- 如何配置 GitLens 使其更适合自己的工作流
- 练习：调整 GitLens 配置并重启 VS Code 观察效果

### 第 10 课：实战演练与工作流总结
- 总结 GitLens 在日常开发中的常用场景
- 用 GitLens 辅助完成一次简单的修改、提交、历史回顾流程
- 练习：在 `git learning/source/Hello-World` 中修改文件、提交，然后用 GitLens 查看本次变更全过程

## 附加内容
- 练习建议：每天 1 节课，学完后用 `git learning/source/Hello-World` 反复实践
- 推荐扩展：Git Graph、GitHub Pull Requests（如果需要更深入的 Git 可视化）
- 关注点：多用 `GitLens` 的 `Line History` 和 `File History`，不要只看提交日志
