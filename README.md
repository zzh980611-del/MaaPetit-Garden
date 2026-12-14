# MaaPetit Garden Lite（非官方界面定制版）

> **本项目不是原版 MaaPetit，也不代表原作者。** 仅提供 Windows x64 精简界面与定制更新组件，不提供原版完整安装包。

## 原作者与原项目

- 原项目：**[MaaPetit](https://github.com/architect9331/MaaPetit)**
- 原作者 / 项目维护者：**[architect9331](https://github.com/architect9331)**，以及原项目所有贡献者。
- 原版下载（必须先下载并完整解压）：**[MaaPetit 官方 Releases](https://github.com/architect9331/MaaPetit/releases)**
- 原项目使用 [AGPL-3.0](https://github.com/architect9331/MaaPetit/blob/main/LICENSE) 许可证。原有版权、署名及许可声明保留。

感谢原作者及贡献者的开发与维护。游戏识别、任务执行、运行资源和基础框架来自原项目；Garden Lite 只进行独立的界面、功能入口与更新流程定制。

## 安装方式（必须先安装官方原版）

1. **前往原作者主页的 Releases 下载与本定制版本号一致的 Windows x64 完整便携 ZIP。** 不要下载官方增量补丁作为基础安装。
2. 完整解压至独立文件夹，关闭正在运行的 MaaPetit，并备份原版 MaaPetit.exe。
3. 在 [本项目 Releases](https://github.com/zzh980611-del/MaaPetit-Garden/releases) 下载同版本的 Garden GUI EXE，将其重命名为 MaaPetit.exe，替换官方目录中的同名程序。
4. 运行 MaaPetit.exe。定制 EXE 无法脱离官方运行环境单独使用。

## 定制功能

- 赶海：联动原版自动跳跃和自动提竿。
- 补充体力、节奏挑战。
- 精简窗口、自动连接和 F9 辅助总开关。
- 独立在线更新渠道：官方基础 ZIP 从原作者的 Release 下载，定制 EXE 从本仓库下载；通过 SHA-256 校验后在本地合并，空闲时安装并重启。不会把原作者的完整运行包上传到本仓库。

## 自动构建与源码

工作流定期检查原项目提供完整 Windows x64 ZIP、版本标签为 vX.Y.Z 或 vX.Y.Z-beta.N 的公开 Release，按 SemVer 选择最新版本；beta 版本会在本仓库标记为预发行。匹配源码提交，验证补丁锚点，编译成功后发布定制 EXE、对应源码补丁、许可证及版本校验信息。失败时不会发布新版本。

本仓库的 [构建工作流](.github/workflows/garden.yml) 即定制源码及构建逻辑。各 Release 的源码补丁可以应用到该 Release 注明的原项目提交，以获得相应完整修改源码。定制部分同样以 AGPL-3.0 授权。请保留原作者署名。

本项目与原作者没有官方合作关系。软件的使用请遵守游戏规则，风险由使用者自行评估。
