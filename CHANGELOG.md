# 更新日志

## v1.2.2 — 首个公开发布版

- 以官方繁体文本和其乐修正补丁为基准完成简体转换：2166 个段落、3072 条字符串。
- 补齐 39 个缺失段落（42 条文本），覆盖物品描述、法莲的信、Alotar 对话、守卫对话和光驱提示。
- 修复 `priest_misc` 的键值粘连错误，以及 `controls_wheeldown` 的 `sting` 拼写错误。
- 新增独立语言 `simpchinese` 与专用字体 `arx_simpchinese.ttf`，不覆盖原版或其乐补丁文件。
- 字体使用 LXGW WenKai GB v1.530 子集，覆盖全部 2078 个游戏用字（1852 个汉字）。
- 安装程序启动时请求管理员权限（UAC）。
- 自动检测游戏目录：Arx Libertatis 注册表、Steam 库和常见路径，可手动选择。
- 游戏目录不可写时回退到 Arx Libertatis 用户数据目录。
- 卸载时移除补丁并把语言设置恢复到安装前；若安装后改动过其他设置则保留这些设置。
- 保留原版英文语音：安装时设置 `audio="english"`。
- 修正高 DPI 下安装窗口过小的问题，恢复 150% 缩放下的正常布局。
- 完整附上霞鹜文楷 GB 的 OFL 1.1 许可证和版权声明；修改版字体的主名称已按 OFL 保留字体名条款更改。

## 发布文件

- `ArxLibertatis-zhCN-Setup-1.2.2.exe`
- `ArxLibertatis-zhCN-1.2.2-Release.zip`
- `SHA256SUMS.txt`
- `OFL.txt`
