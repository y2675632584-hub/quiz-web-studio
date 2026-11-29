# 测评网页工作室

测评网页工作室是一个面向 Codex 的中文 Agent Skill。它帮你从 100 个选题里挑一个，做出完整题库、计分规则和手机打开就能答的纯文字网页。

| 纯文字答题 | 文字结果 |
| --- | --- |
| ![咖啡风味偏好测试的答题界面](assets/preview-question.png) | ![咖啡风味偏好测试的文字结果](assets/preview-result.png) |

配图展示咖啡风味偏好示例的答题与结果。下载 [示例网页](assets/style-gallery.html) 后可用浏览器离线试玩。

## 安装

在准备用 Codex 做测评的项目目录中运行下面两行。

```bash
mkdir -p .agents/skills
git clone https://github.com/y2675632584-hub/quiz-web-studio.git .agents/skills/quiz-web-studio
```

也可以在 GitHub 仓库页点击 **Code → Download ZIP**。解压后把整个文件夹放到项目的 `.agents/skills/quiz-web-studio`，确认里面直接能看到 `SKILL.md`。Codex 会从项目的 `.agents/skills` 目录读取 Skill。[Codex Skills 文档](https://developers.openai.com/codex/skills)

## 使用

在上面的项目中打开 Codex，按需要发出下面的指令。可以从选题开始，也可以直接给出自己的主题。

| 想做什么 | 可以这样说 |
| --- | --- |
| 看选题 | `用 $quiz-web-studio 给我一些选题。` |
| 选题并做题库 | `选 31，先做完整题库、计分规则和结果文案。` |
| 生成网页 | `把刚才的主题做成纯文字答题网页，给我本地预览。` |
| 直接用自己的主题 | `用 $quiz-web-studio 做一个“我的咖啡风味偏好”测试，直接给我可试玩的网页。` |

选题库分成五类，每类 20 个。回复编号或题名都能继续。正式网页按选定的主题生成，默认从第一题开始，提交后显示文字结果和建议。需要导出报告、部署网页或准备小红书商品文案时，可以在同一轮测评工作里接着提出。

## 仓库里的文件

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 测评流程与调用规则 |
| [topic-catalog.md](references/topic-catalog.md) | 全部 100 个选题 |
| [quiz-planning.md](references/quiz-planning.md) | 题库、计分、结果与样例的设计方法 |
| [build-publish.md](references/build-publish.md) | 网页制作、验收、部署与上架流程 |
| [style-gallery.html](assets/style-gallery.html) | 纯文字答题示例 |

流程参考陈又又在视频中展示的做法与公开的 [Youyou Psych Test Studio](https://github.com/ruoruochen/youyou-psych-test-studio)。
