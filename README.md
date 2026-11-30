# Remake Learn 老人自助健康站重构

基于原 WS63E／BS21E 自助健康站项目重构。原项目仅部分实现，报告记载的功能与性能需通过源码、固件和实验重新核验。

- [现场需求、架构与选型](docs/architecture.md) 比较穿戴、手机、匿名卡工位和流动测量车，列出手机独立测温归档的首轮验收方法。
- [GitHub Issues](https://github.com/wj223chens/Remake-Learn/issues)：任务进度和讨论入口。

仓库已导入 BS2X 与 WS63 厂商 SDK。原项目业务应用需按角色接入，新方案的实机状态以各项实验记录为准。本机的 `experiments/` 用于保存现场记录，该目录受 Git 忽略规则管理。
