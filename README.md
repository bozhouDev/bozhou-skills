# 泊舟自媒体 Skills

这里收集的是泊舟日常做 AI / 科技自媒体时常用的 Agent Skills，覆盖 AI 资讯、选题、推文、长文、标题、去 AI 味、配图、公众号发布和 X 发布等工作流。

这些 skill 主要服务于一条内容生产链路：获取信息 -> 找角度 -> 写作 -> 审稿 -> 配图 -> 发布 -> 归档。

## 安全说明

仓库不包含 API Key、账号密码、OAuth token 或本地登录配置。需要密钥的工具统一通过本机环境变量或用户自己的本地配置读取，例如 `~/.skills/.env`、`~/.baoyu-skills/.env`、`~/.xurl`、`~/.config/md2wechat/config.yaml`。

`.gitignore` 已忽略常见的 `.env`、credential、secret、token、private key、本地配置和运行产物文件。

## Skills 一览

| Skill | 用途 |
| --- | --- |
| `ai-daily-newsletter` | 聚合多个 AI 信息源，生成每日 AI 日报和可分享的图文素材。 |
| `aihot` | 查询 AI HOT 的中文 AI 资讯、精选条目、日报、模型发布、产品发布和行业动态。 |
| `article-illustrator` | 分析文章结构，为长文生成信息图、流程图、对比图、框架图等配图并插入文章。 |
| `bozhou-writing-style` | 泊舟的写作风格规范，强调懂行、坦诚、接地气，用直白的话讲复杂问题。 |
| `humanizer-zh` | 审稿和改写中文文本，去除 AI 写作痕迹，让表达更自然、更像真人。 |
| `idea-capture` | 快速记录灵感和碎片想法到 `灵感中心`，按月份归档。 |
| `image-gen` | 调用 OpenAI、Google Gemini、DashScope 生成图片，并可上传到 Cloudflare R2。 |
| `md2wechat` | 将 Markdown 转为微信公众号文章 HTML，支持预览、检查、草稿上传、配图和去 AI 味。 |
| `obsidian-cli` | 通过 Obsidian CLI 读写 vault、管理笔记、任务、属性，也可辅助插件和主题调试。 |
| `podcast-created-skills/powers-tech-narrative` | 把 Richard Powers 的科技叙事方法迁移到 AI 内容写作，让产品、人物和技术故事更有张力。 |
| `podcast-to-article` | 将播客、YouTube 视频或音视频素材通过 NotebookLM 深度提炼后写成长文。 |
| `post-analyze` | 拆解爆款推文、公众号文章、小红书帖子，分析钩子、情绪驱动和传播机制。 |
| `ppt-generator` | 根据内容生成专业 PPT，支持多种视觉风格和自动组装输出。 |
| `quick-tweet` | 把外部链接、英文推文、新闻、开源项目等快速转成适合发布的中文信息推文。 |
| `social-cover-image` | 为文章、X、公众号和社交平台生成封面图，支持不同画幅、配色、渲染风格和文字层级。 |
| `title-generator` | 基于卡兹克标题方法论，为公众号长文和 X 推文生成高点击但不过度标题党的标题。 |
| `topic-extract` | 从 AI 日报、新闻、文章、URL 或粘贴文本中提取适合自媒体写作的选题并写入选题池。 |
| `tweet-writer` | 按泊舟风格创作 X 推文，支持原创推文、引用推文、框架型内容和实战技巧。 |
| `x-skill` | 使用 `xurl` 访问 X API，支持发推、回复、引用、搜索、媒体上传和账号操作，同时强调 token 安全。 |

## 使用方式

把需要的目录复制到项目的 `.claude/skills/`、`.cursor/skills/` 或对应 Agent 支持的 skills 目录中即可。每个 skill 的详细触发条件、依赖和工作流都写在自己的 `SKILL.md` 里。
