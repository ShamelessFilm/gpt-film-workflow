# 把这套制作方法放上 GitHub

[返回首页](README.md)　·　[查看许可](LICENSE)

仓库是供人阅读、复制给 GPT 的中文制作流程。首页是 README.md。没有安装、编译、网页部署、模型账户配置或接口密钥的步骤。下载后打开文本也能使用。

## 发布前

1. 只取公开仓库里的文件。若拿到 ZIP，先解压到一个空目录。打开这一层就能看见 README.md、FIRST.txt、START.txt、GPT-HANDBOOK.txt、LICENSE、PUBLISH.md 和 guide、forms、example、tests 四个目录。保留它们的相对位置。
2. 许可预设为 MIT，署名 One Scene contributors。维护者发布前核实授权和署名，按实际权属处理。已有许可通知须随相应内容保留。可对照 [GitHub 仓库许可说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) 和 [MIT 文本](https://choosealicense.com/licenses/mit/)。
3. 这里分享方法、模板、纸面练习和脱敏的实作笔记。没有附带既有作品的视频、剧本原件、定妆照、声样、音乐、平台账户或生成额度。使用者自己的素材、肖像、声音、服务输出和成片各自确认授权。项目实件放仓库之外。
4. 确认没有加进自己的任务回执、账单、带私人路径的交接、姓名、联系方式、密钥、私有链接、原始媒体或缓存。纸面练习的任务为虚构。example/live 是实作记录，只保留公开用的文字、参数、汇总用量和剪点。别把自己拍的图、视频、原始记录和私人交接提交到示例里。

### 本版多了什么

v3.3.1 根据未登录下载和新聊天试用，补充下载入口、原文复制提醒、动作完成点、声样与槽号的区分，以及剪表说明中的源帧检查。保留以前的练习记录。复制到其他仓库时，把首页下载地址改到你自己的仓库和默认分支。指向固定历史版的链接用于核对以前的实测原文。

v3.3 补入[四种模型和换入口方法](guide/models.md)、[节奏与高潮的实际剪法](guide/rhythm.md)、[来源和核验范围](guide/sources.md)。实作多了 30 秒短剧剪表，换聊多了修表和取钥匙两道题。版本说明可用“从剧本到成片，按实际输入框选模型，按人物反应剪出节奏”。没有附带第三方工具或私有媒体，外链内容的许可各自独立。更新模型信息时请一并记录日期、入口和实测范围。

本版共 100 个文件。按本次查阅的 GitHub 说明，浏览器一次最多上传 100 个文件，单文件最大 25 MiB。不要混入隐藏文件和上层目录。有额外文件或网页端识别不全时，按文件夹分批上传到同一准备分支，检查首页相对链接后再合并。

## 用浏览器上传

建议仓库名 `gpt-film-workflow`，简介可用“用 GPT，把你心里的故事从第一场戏拍到大结局。跨集怎么接、回片穿帮怎么救、高潮在哪一帧切，都有实作拆解和可复制的指令”。

如果拿到 ZIP，先解压并打开能同时看见 README.md 与 guide 的那层。将这一层的文件和子目录一起放到你能管理的目标仓库。在文件上传界面核对路径，预览将要提交的内容，然后按该仓库规则提交。操作入口以 [GitHub 上传文件官方指南](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) 为准。只传一个压缩包会让访客无法从首页逐项阅读。如果已有同名文件，先比较差异，保留原分支。

## 分享前换一个读者角度

- 从仓库首页能打开[短指令](FIRST.txt)、[节奏重剪](example/live/recut.md)、[总指令](START.txt)、[实作图音和正文](example/live/takes.md)、[网页时间线](example/live/web-edit.csv)、[分轨画面](example/live/timeline.csv)、[原声](example/live/audio.csv) 和 [换聊天测试](tests/live.md)。
- 复制总指令，另起一行加自己的故事。收到的第一版应该是可继续制作的创作内容。
- 下载干净副本后，在没有本地项目的情况下还能按[试用步骤](tests/README.md)找到全部文件。外部链接只供维护者核对，核心流程可离线阅读。
- 反馈问题可提供脱敏的“我贴了哪段、期待什么、实际发生了什么、哪一处最先出错”。不要在公开讨论里发私人素材。
