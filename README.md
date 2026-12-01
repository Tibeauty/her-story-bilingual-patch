# her story文中补丁

《Her Story / 她的故事》**AI 制作的中英双语补丁**：录像字幕中文在上、英文在下；游戏桌面的两个 README 保留英文，在下方追加中文翻译。

> 本补丁的代码和中文译文由 OpenAI Codex / ChatGPT 根据玩家需求编写，由 Tibeauty 整理发布。不是官方汉化，也不是专业汉化组作品。译文未经专业本地化校对，可能存在理解偏差，欢迎反馈。

![Her Story 中英双语字幕效果](./preview.png)

## 下载与功能

- 271 段录像、1,379 条带时间轴字幕。中文、英文同时显示，保留原时间点。
- `Readme.txt` 和 `REALLY Readme!!!.txt`：完整英文之后追加中文。
- 保留英文检索逻辑：**搜索时仍输入英文关键词**。


## 安装方法

1. 退出 Her Story。若装过其他汉化，先恢复干净原版；不要混装。
2. 在 Steam 中右键游戏 → 管理 → 浏览本地文件，复制包含 `HerStory.exe` 的文件夹路径。
3. 解压本补丁到**游戏目录以外**的文件夹。
4. 双击 `Install.cmd`，按提示粘贴游戏文件夹路径。它会安装依赖、校验版本、生成补丁、备份并安装。
5. 从 Steam 启动游戏，在游戏设置里勾选 **Video subtitles**。桌面 README 的中文在原英文下方，需要向下滚动。

也可以在补丁目录打开终端，执行（把示例路径换成自己的）：

```powershell
py -3.12 -m pip install -r requirements.txt
py -3.12 patch.py --game-dir "D:\SteamLibrary\steamapps\common\HER STORY" --install
```

只生成文件、不安装：

```powershell
py -3.12 patch.py --game-dir "D:\SteamLibrary\steamapps\common\HER STORY" --output generated
```

若提示文件版本不匹配，请先恢复原版再重试。Steam 的“验证游戏文件完整性”可能移除已有 MOD，请先保留自己的修改备份。不要关闭安全软件或强行跳过哈希检查。

## 不想手动操作？把这段提示词发给 AI

复制下面整段，替换方括号中的路径。AI 需要能访问你的本机文件和运行命令；普通网页聊天无法直接替你安装。

```text
请帮我安装 Tibeauty 发布的《Her Story》AI 中英双语补丁。
补丁已解压到：[补丁文件夹绝对路径]。
游戏安装在：[包含 HerStory.exe 的文件夹绝对路径；不知道时请从 Steam 库配置查找]。

请先阅读 README.md 和 patch.py，确认这是录像中英双语字幕及两个 README 英中对照补丁。确认游戏已退出，使用 Python 3.12 安装 requirements.txt 中的依赖，再运行：
py -3.12 patch.py --game-dir "实际游戏目录" --install

必须保留英文字幕、原时间轴和英文检索文本，不修改存档。使用脚本的原版哈希校验和备份机制；版本不符、已有其他补丁、缺少字体或安全软件拦截时先停下并报告，不绕过检查、不关闭安全软件。
完成后核对 generated/validation.json 和已安装文件的 SHA-256，条件允许时从 Steam 启动游戏，确认 Video subtitles 已启用，检查中英字幕及两个 README 下方的中文。告诉我安装结果和恢复方法。
```

## 恢复原版

退出游戏后双击 `Restore.cmd`，输入同一个游戏目录，或执行：

```powershell
py -3.12 patch.py --game-dir "D:\SteamLibrary\steamapps\common\HER STORY" --restore
```

原版备份在 `HerStory_Data/HerStory-Bilingual-Original`，安装记录在 `HerStory_Data/herstory-bilingual-receipt.json`。恢复脚本先检查文件是否被后续更新或其他 MOD 改动，异常时停止。备份会保留。

## 文件说明与反馈

- `patch.py`：生成、安装、校验和恢复工具。
- `zh-*.tsv`：中文字幕，格式为 `编号|中文`（含剧情剧透）。
- `readme-zh.json`：两个游戏桌面说明文件的中文。
- `requirements.txt`：构建依赖；不会随包捆绑这些库。
- `Install.cmd` / `Restore.cmd`：Windows 启动脚本。

发布前已在作者本机验证：生成文件与实际运行的补丁逐字节一致；录像可同时显示中英文；两个 README 可滚动到中文末尾。**没有逐条播放全部 1,379 条字幕，也没有覆盖其他系统或游戏版本的测试。**

反馈翻译问题请提供录像编号或英文原句；反馈安装问题请提供错误文本和游戏版本，避免公开个人路径、账号或存档信息。

游戏及其原始文字、影像等权利归原权利人所有。依赖工具分别遵循各自许可证；本项目不代表原游戏开发者或 OpenAI 官方汉化项目。
