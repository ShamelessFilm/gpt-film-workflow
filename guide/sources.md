# 哪些资料影响了做法，哪些仍是线索

[回首页](../README.md)　·　[按镜头选模型](models.md)　·　[按情绪剪片](rhythm.md)　·　[查看实际剪点](../example/live/recut.md)

**查阅日期为 2026-12-29。** 这是一次有范围的查验。发布日期、版本、能看见的原文、自己用过的功能分别记。相同名字的不同入口不要互相代填。读者不必安装以下项目或注册新服务。这里没有复制第三方代码、课程、图片、声音和视频。

## 开源项目

| 查过的版本或页面 | 实际用到哪一步 | 保留什么边界 |
| --- | --- | --- |
| [PySceneDetect v0.7.4，12 月 5 日](https://github.com/Breakthrough/PySceneDetect/releases/tag/v0.7.4) · [检测器说明](https://www.scenedetect.com/docs/latest/api/detectors.html) | 在本地对两份真实无字成片运行默认检测和短镜调整，逐项对照剪表 | 只提示画面变化。漏报短镜不等于素材没拍，多报渐黑也不等于多剪了一刀 |
| [FFmpeg 项目](https://github.com/FFmpeg/FFmpeg) · [音视频滤镜手册](https://ffmpeg.org/ffmpeg-filters.html) | 实际用来导出、解码，测低电平、响度与真峰值。用同一句原声校准比较小样 | 工具不知道一个人是否在犹豫。这里的静音检测仅用来标出回看区间 |
| [Drama Skills v0.14.3，12 月 24 日](https://github.com/zenstory-ai/drama-skills/releases/tag/v0.14.3) · [剪辑技能说明](https://github.com/zenstory-ai/drama-skills/blob/main/skills/short-drama-edit/SKILL.md) | 对照发布记录后把表演停顿从剧本带进剪表，逐切点检查，把断线任务与新增任务分开 | 借鉴工作方法，未安装该工具、运行其脚本、使用模型代投或复制其模板 |
| [auto-editor 使用说明](https://github.com/WyattBlue/auto-editor) | 调研了按活动程度剪片的做法。改为先圈出低电平段，再对照表情 | 本次没有运行该程序。它适用的场景要另测，未把自动去静音接入主流程 |

### 可选的本地复核方法

用同一份整片导出件，关掉烧录字幕和审片标记，确认帧率。剪表中的变速控制点不一定是看得见的换镜。先把想找的切口独立列好，再对照程序结果。网页用户可跳过本节，按[不用代码的方法](rhythm.md)做。

以下示例只读名为 film.mp4 的本地副本。自适应检测默认最小镜长为 15 帧，另试 6 帧。这里按本例 24 fps 恒定帧率读取帧号，第一幅为第 0 帧。变帧率素材需另核原始时间戳。

```python
import scenedetect as scene

for detector in (scene.AdaptiveDetector(), scene.AdaptiveDetector(min_scene_len=6)):
    spans = scene.detect("film.mp4", detector, start_in_scene=True)
    print([a.frame_num for a, b in spans[1:]])
```

已有 FFmpeg 的读者可用以下两行只输出日志。先标出安静段，再比整片响度。对照原片表情，决定保留或修改。

```sh
ffmpeg -hide_banner -nostats -i film.mp4 -vn -af silencedetect=n=-40dB:d=0.30 -f null -
ffmpeg -hide_banner -nostats -i film.mp4 -vn -af ebur128=peak=true:framelog=verbose -f null -
```

本次还用相同素材比较了 −35 和 −45 dB 两档。逐帧数字和漏报位置见[实测表](rhythm.md)。样本是同一场戏的两种剪法。没有据此推断其他片型的命中率。

## 模型和入口

| 一手资料或接入方说明 | 可以怎样用 | 不能由它证明什么 |
| --- | --- | --- |
| [可灵 4.5 Preview 功能与常见问题](https://kling.ai/feature/kling-4-5-preview) · [12 月 28 日可灵创作教程](https://kling.ai/blog/kling-4-5-preview-ai-anime-video-generation) | 当前功能页说 Video Generation 只支持 Keyframes。创作教程另有分开使用人物与背景参考的表述。有冲突时只按自己实际看到的输入槽编写 | 不能从教程推定所有账号有多图、额外声音参考或中间帧。草稿和正式生成可能分别收费 |
| [火山方舟 2.6 与 2.5 系列教程](https://docs.volcengine.com/docs/ark/seedance-2-5-and-2-6?lang=zh) · [即梦 2.5](https://jimeng.jianying.com/tools/seedance-2-5) · [Runway 的 2.6 教程，12 月 17 日](https://runway.com/articles/how-to-use-seedance-2-6) | 核对参考、编辑与延长。方舟此处单次最长 30 秒。给每份材料指定用途，按动作而非时间上限分批 | 接口限制、接入方套餐、即梦网页实际可选值分别核。本片实投仅能证明[当时这五次设置](../example/live/takes.md) |
| [阿里云 HappyWan 模型说明](https://help.aliyun.com/zh/model-studio/happywan-guide) · [提示词指南](https://help.aliyun.com/zh/model-studio/happywan-video-generation-prompt-guide) | 选参考、首尾帧、编辑或延长。按秒和可见事件说明怎么改。保留一份没改的源片 | 45 秒是该说明的上限。不能保证所有接入站相同，或局改后范围之外逐帧不变。[HappyHorse 1.0 编辑](https://help.aliyun.com/zh/model-studio/happyhorse-1-0-video-edit)另有独立说明 |

## 视频教程和剪辑经验

| 查到的材料 | 本次实际核到的范围 | 可以拿来做什么 |
| --- | --- | --- |
| [B 站，12 月 21 日上线的系列第 8 节](https://www.bilibili.com/video/BV1CBUZzGETH/?p=8) | 看过选集，抽看开头与 08:33–08:41 附近的分段分镜表画面。未通看全系列 | 初稿按段写清时长和镜头意图，再补观众信息、运镜停点与反应。标题集数、课程宣传不能代替实际内容 |
| [抖音，12 月 18 日 HappyWan 短剧实例](https://www.douyin.com/video/7720474757623205163) | 看过简介、章节和局改处画面。01:12 进入调整，约 01:22 屏幕里同时标注小段与原片时码。演示使用 RunningHub | 另加成片位置，把三套时间分开。[换聊天练习](../tests/short.md)实际查到过度外推。没采用示范中的成本承诺 |
| [YouTube，12 月 15 日可灵操作讲解](https://www.youtube.com/watch?v=5kTybY1dh3s) | 查阅章节与法语转写。15:57–16:36 讲同一地点的起止构图。约 17:02 起讲声音，19:22 后谈当时入口限制 | 两幅图尽量同源，文字重点交代中间怎样走到落幅。片中产品设置须回官方页核实 |
| [YouTube，12 月 23 日 Seedance 2.6 示范](https://www.youtube.com/watch?v=QzlCLdnwefo) | 查阅章节与法语转写约 04:51–05:52。该例用 OpenArt，分两段，第二段重新挑参考 | 每批重核材料。涉及末态和原声继承时等第一条回来。两段并发的示范不能直接套用 |
| [X 上可灵原帖线索](https://x.com/Kling_ai/status/2132489260481613928) · [HappyWan 原帖线索](https://x.com/HappyWanAI/status/2129968179116113926) | 搜到公开链接，未能可靠读取原帖全文或演示。没有采信转述的操作参数 | 保留给后续复查。选型以能读到的官方说明和当前界面为准 |
| [Adobe 的声画错开剪法](https://www.adobe.com/creativecloud/video/discover/j-cut-and-l-cut.html) · [Frame.io 关于停顿的剪辑师访谈](https://blog.frame.io/2017/05/08/edit-with-silence/) | 读过原理和经验，属于长期可用的剪辑方法 | 从反应倒推剪点，做同一句话的两种剪法。适当安静不等于删掉整个声轨 |
| [新华网 12 月 22 日的微短剧报道](https://www.news.cn/politics/20261222/32d7aa9db9644cbe92e2e5ccbb9b5f42/c.html) | 参考对人物与叙事连续性的讨论 | 观众能否说出人物的选择值得单独验证。没有把行业观察写成留存率公式 |

更新时先记下日期和入口，给每条新说法标“页面已读、对话已试、实际回片、已剪入、已验导出、观众反馈”中能证明的一项或几项。若只看过宣传片，写清还差哪一步。网页改版后先换示例和使用条件，保留旧片当年的实测记录。
