# BananaHub Agent Catalog

Generated: 2026-12-20T11:35:59.594Z

BananaHub is the installable template network for BananaHub Skill.
Use `catalog.json` for structured access. This markdown file is a readable digest of the merged catalog.

## Entry Points

- Site: https://bananahub.ai/
- Agent Initialization JSON: https://bananahub.ai/agent-init.json
- Agent Initialization: https://bananahub.ai/agent-init.md
- Merged Catalog JSON: https://bananahub.ai/catalog.json
- Curated Catalog JSON: https://bananahub.ai/catalog-curated.json
- Discovered Catalog JSON: https://bananahub.ai/catalog-discovered.json
- llms.txt: https://bananahub.ai/llms.txt

## Curated Templates (15)

### app-web-logo-system
- Title: App and Web Logo Workflow / App/Web Logo 生成工作流
- Type: workflow
- Profile: text-heavy
- Difficulty: intermediate
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: logo, app图标, web logo, favicon, 品牌标识, icon, wordmark, maskable
- Description: Guide the agent through building a usable app and web logo system: first lock the brand idea and the most restrictive platform constraints, then generate an icon-first mark, then derive web lockups and platform-safe variants without letting the concept drift.
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/app-web-logo-system`
- Install Command: `bananahub add bananahub-ai/templates/app-web-logo-system`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=app-web-logo-system
- Template Source: https://github.com/bananahub-ai/templates/tree/main/app-web-logo-system
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/app-web-logo-system/samples/sample-3-pro-01.png

### article-illustration-workflow
- Title: Article Illustration Workflow / 文章配图工作流
- Type: workflow
- Profile: diagram
- Difficulty: intermediate
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 文章配图, 文章插图, 博客配图, 教程配图, blog, article, editorial, tutorial, docs, explainer
- Description: Guide the agent through turning an article, tutorial, or one important paragraph into a compact illustration pack: read the source first, decide which sections deserve images, write a small outline, then generate visuals that clarify the article instead of decorating it.
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/article-illustration-workflow`
- Install Command: `bananahub add bananahub-ai/templates/article-illustration-workflow`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=article-illustration-workflow
- Template Source: https://github.com/bananahub-ai/templates/tree/main/article-illustration-workflow
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/article-illustration-workflow/samples/sample-3-pro-01.png

### article-one-page-summary
- Title: 文章一图流解读
- Type: workflow
- Profile: general
- Difficulty: beginner
- Source Layer: curated
- Distribution: bundled
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 文章解读, 一图流, 长文总结, 知识卡片, article, summary, infographic, one-pager
- Description: 1. 从{{article}}提取文章的结论、证据和必要限定。缺失原文时索取材料。 2. 依据{{audience}}整理标题和短文案，明确数字、单位和引语来源。 3. 用下方提示生成，按原文复核。需要逐字准确时将正文单独排版。
- Primary Action: use
- Primary Command: `/bananahub use article-one-page-summary`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Fbananahub-skill&template_id=article-one-page-summary
- Template Source: https://github.com/bananahub-ai/bananahub-skill/tree/main/references/templates/article-one-page-summary

### asset-style-consistency-pack
- Title: Local Asset Style Consistency Workflow / 本地素材风格统一工作流
- Type: workflow
- Profile: general
- Difficulty: advanced
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 素材包, 风格统一, 多图一致性, reference, batch, consistency, edit
- Description: Guide the agent through creating a consistent asset pack from local images: first lock one approved style anchor, then propagate the same style and constraints across additional assets without letting color, composition logic, or character identity drift.
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/asset-style-consistency-pack`
- Install Command: `bananahub add bananahub-ai/templates/asset-style-consistency-pack`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=asset-style-consistency-pack
- Template Source: https://github.com/bananahub-ai/templates/tree/main/asset-style-consistency-pack
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/asset-style-consistency-pack/samples/sample-3-pro-01.png

### background-replace-edit
- Title: 背景替换编辑
- Type: prompt
- Profile: general
- Difficulty: beginner
- Source Layer: curated
- Distribution: bundled
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 背景替换, 图片编辑, 商品编辑, 人像编辑, background, edit, retouch
- Description: 只将图一中主体背后的场景换成{{new_background}}。保留主体的轮廓、姿态、颜色、文字和标志。让背景的透视、光向与接触阴影配合原图。
- Primary Action: use
- Primary Command: `/bananahub use background-replace-edit`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Fbananahub-skill&template_id=background-replace-edit
- Template Source: https://github.com/bananahub-ai/bananahub-skill/tree/main/references/templates/background-replace-edit

### clean-anime-wallpaper
- Title: Clean Color-Mass Anime and Game Wallpaper / 清爽大色块动漫游戏壁纸
- Type: prompt
- Profile: illustration
- Difficulty: beginner
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 壁纸, 动漫, 游戏, 二次元, 大色块, 电脑壁纸, 手机壁纸, anime, wallpaper
- Description: 适合动漫角色、游戏角色和二次元场景的清爽壁纸。重点不是把主体缩成一个小图标，也不是把背景虚化，而是用较少的大色块组织构图，把有限的细节留给角色辨识和视觉焦点。 从用户原始提示词发展而来，完整保留其英文视觉约束。默认不添加标题、台词、装饰颗粒或海报元素。只填主体即可使用；配色、场景和画幅按需调整。
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/anime-game-wallpaper-kit`
- Install Command: `bananahub add bananahub-ai/anime-game-wallpaper-kit`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Fanime-game-wallpaper-kit&template_id=clean-anime-wallpaper
- Template Source: https://github.com/bananahub-ai/anime-game-wallpaper-kit/tree/main
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/anime-game-wallpaper-kit/main/samples/sample-gpt-image-2.5-flare-01.png

### consistent-character-storyboard
- Title: Consistent Character Storyboard Workflow / 角色一致性分镜工作流
- Type: workflow
- Profile: general
- Difficulty: intermediate
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 分镜, 角色一致性, 故事板, storyboard, contact-sheet, multi-shot
- Description: Guide the agent through a repeatable storyboard exploration workflow: first lock a master character reference, then explore multi-shot boards, then iterate with single-variable edits so the character stays consistent across frames without overcommitting too early to a final story layout.
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/consistent-character-storyboard`
- Install Command: `bananahub add bananahub-ai/templates/consistent-character-storyboard`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=consistent-character-storyboard
- Template Source: https://github.com/bananahub-ai/templates/tree/main/consistent-character-storyboard
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/consistent-character-storyboard/samples/sample-3-pro-01.png

### cute-sticker
- Title: Cute Chibi Sticker Pack / Q版贴纸表情包
- Type: prompt
- Profile: sticker
- Difficulty: beginner
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 贴纸, 表情包, Q版, 可爱, chibi
- Description: 生成 Q 版可爱贴纸/表情包。大头小身、表情夸张、白色背景带描边，适合微信/Telegram 表情包或社交媒体贴纸。
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/cute-sticker`
- Install Command: `bananahub add bananahub-ai/templates/cute-sticker`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=cute-sticker
- Template Source: https://github.com/bananahub-ai/templates/tree/main/cute-sticker
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/cute-sticker/samples/sample-3.1-flash-01.png

### cyberpunk-city
- Title: Cyberpunk City Nightscape / 赛博朋克城市夜景
- Type: prompt
- Profile: photo
- Difficulty: beginner
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 赛博朋克, 城市, 夜景, 科幻, neon
- Description: 一键生成赛博朋克风格的城市夜景。霓虹灯光、雨水反射、未来感建筑，适合用作桌面壁纸、概念设定、社交媒体封面。
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/cyberpunk-city`
- Install Command: `bananahub add bananahub-ai/templates/cyberpunk-city`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=cyberpunk-city
- Template Source: https://github.com/bananahub-ai/templates/tree/main/cyberpunk-city
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/cyberpunk-city/samples/sample-3.1-flash-01.png

### github-repo-visual-kit
- Title: GitHub Repository Visual Kit / GitHub 仓库运营视觉套件
- Type: workflow
- Profile: diagram
- Difficulty: intermediate
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: GitHub, README, 仓库配图, 信息图, 部署指南, repo, infographic, deployment, hero
- Description: Create GitHub-ready visual assets from verified repository context: a README hero image for user attraction, a target-user infographic for fast understanding, or a deployment guide image for first successful use. Marketing clarity matters, but factual accuracy wins.
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/github-repo-visual-kit`
- Install Command: `bananahub add bananahub-ai/templates/github-repo-visual-kit`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=github-repo-visual-kit
- Template Source: https://github.com/bananahub-ai/templates/tree/main/github-repo-visual-kit
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/github-repo-visual-kit/samples/sample-gpt-image-2-01.png

### info-diagram
- Title: 信息图一页卡
- Type: prompt
- Profile: general
- Difficulty: beginner
- Source Layer: curated
- Distribution: bundled
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 信息图, 一页图, 流程图, 知识卡片, infographic, diagram, one-pager
- Description: 把{{topic}}画成一张读者能一眼看懂的信息图。图上只写{{labels}}，关系与顺序遵循“{{relationships}}”。流程用箭头表示先后，对比项并排放置。
- Primary Action: use
- Primary Command: `/bananahub use info-diagram`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Fbananahub-skill&template_id=info-diagram
- Template Source: https://github.com/bananahub-ai/bananahub-skill/tree/main/references/templates/info-diagram

### minimal-wallpaper
- Title: Minimal Phone Wallpaper / 极简手机壁纸
- Type: prompt
- Profile: minimal
- Difficulty: beginner
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 极简, 壁纸, 手机, 留白, 简约
- Description: 生成极简风格手机壁纸。大面积留白、单一主体、克制的配色，适合 iPhone/Android 锁屏和主屏壁纸。
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/minimal-wallpaper`
- Install Command: `bananahub add bananahub-ai/templates/minimal-wallpaper`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=minimal-wallpaper
- Template Source: https://github.com/bananahub-ai/templates/tree/main/minimal-wallpaper
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/minimal-wallpaper/samples/sample-3.1-flash-01.png

### product-white-bg
- Title: 电商白底产品图
- Type: prompt
- Profile: general
- Difficulty: beginner
- Source Layer: curated
- Distribution: bundled
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 产品图, 电商, 白底, 商品主图, catalog, ecommerce, product
- Description: 在纯白背景上完整展示{{product}}。用柔和侧光表现材质，保留自然的接触阴影。若有原图，保持商品的角度、颜色、包装文字与标志。画面只出现商品本身。
- Primary Action: use
- Primary Command: `/bananahub use product-white-bg`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Fbananahub-skill&template_id=product-white-bg
- Template Source: https://github.com/bananahub-ai/bananahub-skill/tree/main/references/templates/product-white-bg

### readme-launch-visual
- Title: README Launch Visual Workflow / README 启动视觉工作流
- Type: workflow
- Profile: text-heavy
- Difficulty: intermediate
- Source Layer: curated
- Distribution: remote
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: README, 头图, 海报, 封面, OG, launch, hero, banner
- Description: Guide the agent through converting README or positioning text into one launch-ready visual with locked copy, a clear headline hierarchy, and a visual metaphor that matches the actual product instead of generic AI poster aesthetics.
- Primary Action: install
- Primary Command: `bananahub add bananahub-ai/templates/readme-launch-visual`
- Install Command: `bananahub add bananahub-ai/templates/readme-launch-visual`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Ftemplates&template_id=readme-launch-visual
- Template Source: https://github.com/bananahub-ai/templates/tree/main/readme-launch-visual
- Preview Image: https://raw.githubusercontent.com/bananahub-ai/templates/main/readme-launch-visual/samples/sample-3-pro-01.png

### repo-explainer-diagram
- Title: 代码库讲解图
- Type: workflow
- Profile: general
- Difficulty: beginner
- Source Layer: curated
- Distribution: bundled
- License: CC-BY-4.0
- Official: yes
- Featured: no
- Pinned: no
- Tags: 代码库, 项目结构, 架构图, README, repo, codebase, architecture, explainer
- Description: 1. 从仓库说明和入口代码提取{{goal}}的模块与调用方向。若只收到项目名，先取得源码或经确认的结构摘要。排除凭据、私有地址和无关实现。 2. 用已核实的模块名与关系构图。需要严格拓扑时优先使用图表代码或 SVG。 3. 检查图中每条边和标签的来源。用户接受后可按指定改动继续编辑。
- Primary Action: use
- Primary Command: `/bananahub use repo-explainer-diagram`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=bananahub-ai%2Fbananahub-skill&template_id=repo-explainer-diagram
- Template Source: https://github.com/bananahub-ai/bananahub-skill/tree/main/references/templates/repo-explainer-diagram

## Discovered Templates (2)

### artisan-portrait
- Title: Environmental Artisan Portrait / 匠人环境人像
- Type: prompt
- Profile: photo
- Difficulty: beginner
- Source Layer: discovered
- Distribution: remote
- License: NOASSERTION
- Official: no
- Featured: no
- Pinned: no
- Tags: 人像, 摄影, 匠人, 工坊, portrait, artisan, workshop, editorial
- Description: 生成有明确职业身份、环境叙事和摄影语言的匠人人像。适合陶艺师、木工、花艺师、面包师、制表师等“人物 + 手上动作 + 工作空间”场景。
- Primary Action: install
- Primary Command: `bananahub add zkywalker/nanobanana-artisan-portrait`
- Install Command: `bananahub add zkywalker/nanobanana-artisan-portrait`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=zkywalker%2Fnanobanana-artisan-portrait&template_id=artisan-portrait
- Template Source: https://github.com/zkywalker/nanobanana-artisan-portrait/tree/main
- Preview Image: https://raw.githubusercontent.com/zkywalker/nanobanana-artisan-portrait/main/samples/sample-3-pro-01.png

### city-landmark-diorama
- Title: City Landmark Diorama Workflow / 城市地标沙盘工作流
- Type: workflow
- Profile: 3d
- Difficulty: intermediate
- Source Layer: discovered
- Distribution: remote
- License: NOASSERTION
- Official: no
- Featured: no
- Pinned: no
- Tags: 城市沙盘, 城市地标, 建筑模型, isometric, diorama, cityscape, landmark, miniature
- Description: Guide the agent through turning a city name or a mixed Chinese brief into a reusable English prompt for a premium square city diorama. The workflow can auto-resolve landmarks, geography, vegetation, and cultural micro-details, or accept direct overrides when the user wants exact control.
- Primary Action: install
- Primary Command: `bananahub add zkywalker/nanobanana-city-landmark-diorama`
- Install Command: `bananahub add zkywalker/nanobanana-city-landmark-diorama`
- Usage Stats: https://worker.bananahub.ai/api/usage-stats?repo=zkywalker%2Fnanobanana-city-landmark-diorama&template_id=city-landmark-diorama
- Template Source: https://github.com/zkywalker/nanobanana-city-landmark-diorama/tree/main
- Preview Image: https://raw.githubusercontent.com/zkywalker/nanobanana-city-landmark-diorama/main/samples/sample-3-pro-01.png

