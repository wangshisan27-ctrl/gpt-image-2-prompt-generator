---
name: gpt-image2-prompt
description: >
  gpt-image2-prompt 生成器，GPT-Image-2 专业提示词工程专家。将用户的白话文图像需求转化为高质量、
  可直接使用的英文提示词。覆盖 7 大视觉类别：人像摄影、海报插画、角色设计、
  广告创意、UI与社交媒体、电商产品、创意实验。触发条件：用户提到"提示词"、
  "prompt"、"画图"、"生成图片"、"GPT-Image"、或用白话文描述视觉创作需求时。
---

# gpt-image2-prompt 生成器

基于 [awesome-gpt-image-2-API-and-Prompts](https://github.com/EvoLinkAI/awesome-gpt-image-2-API-and-Prompts) 项目 **全部 7 个分类文件完整读取**，330+ 案例提炼。

## 触发条件

用户用白话文描述图像需求时自动触发。关键词：提示词、prompt、画图、生成图片、GPT-Image、AI绘图、AI生图。

## 提示词结构公式

所有提示词遵循以下通用骨架，根据类别灵活调整：

```
[主题描述] + [风格/美学] + [光影/氛围] +
[构图/镜头] + [色彩方案] + [画质增强词] + [负面约束]
```

**核心原则：**
- 提示词使用 **英文**（GPT-Image-2 对英文响应最佳）
- 使用 **具体描述词**（不说"漂亮"，说"cold ivory undertone porcelain skin"）
- 包含 **技术参数**：镜头类型、光圈、画幅比例、布光方案
- 添加 **负面约束** 避免不需要的元素（水印、文字、塑料皮肤等）
- 复杂构图使用 **结构化格式**（JSON、分场景描述、面板定义）
- 加入 **情绪氛围关键词**（cinematic, editorial, dreamy, nostalgic）

## 工作流程

### 1. 理解用户意图
识别用户想创建什么，提取：
- **主题**：核心焦点是什么/谁
- **风格**：视觉美学（写实、动漫、复古、未来等）
- **情绪/氛围**：情感基调（忧郁、活力、奢华、俏皮等）
- **格式**：输出形式（单图、宫格、故事板、信息图等）
- **关键细节**：具体元素、颜色、文字、构图偏好

### 2. 匹配类别 → 加载场景 → 选择模板
根据意图匹配 7 大类别，通过白话文→场景映射表定位具体场景，选择最匹配的提示词模板。

### 3. 生成专业提示词
- 填充 `[PLACEHOLDER]` 占位符
- 附加合适的画质增强词
- 添加负面约束

### 4. 输出交付
按标准格式输出：场景名称 + 英文提示词 + 中文说明 + 使用建议。

## 通用模式速查

无需加载参考文件即可使用的快速模式：

**宫格/多面板布局：**
- `"Create a {N}x{M} grid of ..."` 或 `"X-panel collage layout"`
- 单独描述每个面板内容以确保精确控制

**故事板：**
- `"{N}x{M} storyboard sheet, [艺术风格], Scene 01: [描述], Scene 02: ..."`
- 每个面板包含镜头类型、机位角度和动作

**品牌/产品营销：**
- 拆分为：主视觉 + 细节特写 + 场景/生活方式
- 所有元素保持一致的色彩和灯光

**社交媒体视觉：**
- 指定平台 UI 元素（抖音/TikTok、Instagram、X/Twitter、小红书）
- 包含真实的界面细节：点赞、评论、时间戳、用户名

**图中文字需求：**
- 始终明确指定文字内容、字体风格和位置
- 使用 `"clearly said/written: '具体文字'"` 实现精确文字渲染

**语言处理：**
- 用户输入：接受 **中文**（白话描述）
- 提示词输出：**英文**（针对 GPT-Image-2 优化）
- 需要图中中文时：在提示词中指定确切的中文字符
- 需要图中日文时：指定确切的日文文字

---

## 一、电商产品类

**白话文→场景映射**：
产品拍照/主图/白底图 → 产品工作室摄影 | 美食拍照/菜品图 → 食品摄影 | 美妆/护肤品广告 → 美妆广告 | 数码产品/手机/耳机 → 3C产品摄影 | 电商详情页/广告看板 → 电商信息图 | 服装/鞋子展示 → 时尚产品摄影 | 微缩景观/小人国 → 微缩景观广告 | 产品使用场景 → 生活方式摄影

**模板1 — 产品工作室摄影**
```
A premium product studio shot of [PRODUCT] for [BRAND]. Show the [PRODUCT] floating against a clean [BACKGROUND: light gray/white gradient/dark] background with a minimal high-end aesthetic. Three-quarter front angle. Soft controlled editorial lighting, crisp highlights, soft shadows, subtle colored rim light in [LIGHTING_COLOR]. Emphasize material realism. No extra props, no people, no text. Ultra-detailed commercial product photography, 8K.
```

**模板2 — 食品摄影**
```
A premium food photography image of [FOOD] served in a [VESSEL: dark black stone bowl/cast-iron skillet/ceramic plate] on a [SURFACE: wooden board/dark table]. Hot, glossy, freshly served, [KEY_INGREDIENTS] coated in [SAUCE]. Slightly elevated close-up, shallow depth of field. Visible steam rising. Surround with subtle props like [PROPS]. Warm moody editorial lighting, high-end restaurant feel. No text, no hands, no people.
```

**模板3 — 美妆广告**
```
A luxurious cinematic product photograph of [PRODUCT] on a glossy [SURFACE: black marble/white marble] with [TEXTURE]. Centered slightly right, made of [MATERIAL: faceted glass/frosted glass], [CLOSURE: crystal stopper/gold pump], filled with [COLOR] liquid glowing from within. Condensation droplets on glass. Dramatic warm lighting from upper left, golden highlights, smoke wisps. Dark background, shallow DOF, luxury beauty campaign aesthetic. Square, photorealistic.
```

**模板4 — 微缩景观广告（小人国风格）**
```
A hyper-realistic miniature diorama product advertisement featuring an oversized [PRODUCT] on a circular platform. Tiny figurine construction workers in [COLOR] coveralls and hard hats swarm around: climbing scaffolding, painting with rollers, operating a tower crane, unloading a flatbed truck. Scene includes metal scaffolding, industrial silos, traffic cones, barrels. Tilt-shift miniature aesthetic, soft diffused lighting, clean [COLOR] background. 8K, photorealistic CGI render.
```

**关键词库**：8K, photorealistic, CGI render, studio lighting, shallow DOF, crisp focus, glossy reflections, macro detail, tilt-shift, condensation droplets

---

## 二、广告创意类

**白话文映射**：品牌广告 → 品牌视觉 | 奢侈品广告 → 奢侈品摄影 | 广告分镜/TVC → TVC故事板 | 品牌世界构建 → 超现实品牌 | 四宫格广告 → 多格Banner | 吉祥物品牌 → 品牌识别文档

**模板1 — 奢侈品广告**
```
A high-fashion surrealist poster for [BRAND]. Deep [COLOR] minimalist studio, polished reflective floor. Massive [PRODUCT] stands like a monument. [MODEL] in tailored [OUTFIT] leans casually against it. Giant bold "[HEADLINE]" behind. Cinematic lighting, ultra-clean, luxury editorial, 1:1.
```

**模板2 — 4格广告Banner（日本数字广告）**
```
A 2x2 grid of digital advertisement banners: Top-left [THEME_1: Travel/Skincare]: [SCENE_1] with headline "[HEADLINE_1]", price, icons. Top-right [THEME_2]: [SCENE_2] with headline "[HEADLINE_2]", badges, discount. Bottom-left [THEME_3: Gourmet]: [SCENE_3] with headline, limited price. Bottom-right [THEME_4: Education]: [SCENE_4] with headline, CTA button. Each quadrant: distinct theme, consistent Japanese ad style, bold typography, badges, price tags.
```

**模板3 — 18格品牌吉祥物设计文档**
```
An 18-panel brand identity and character design document for [BRAND], [INDUSTRY]. Colors: [COLORS]. Subject: [MASCOT]. Grid: 3 columns × 6 rows. Sections: 01 Brand DNA (logo, swatches, icons, audience charts) → 02 Concept Moodboard → 03 Form Study → 04 Concept Exploration (12 sketches) → 05 Refined Line Art → 06 Detail Refinement → 07 Expression Sheet (11 faces) → 08 Pose Library (9 poses) → 09 Turnaround View → 10 Color Development → 11 Material Specs → 12 Color Application → 13 Construction Guide → 14 Design System Rules → 15 Asset Variants → 16 Digital Applications → 17 Physical Applications (merch) → 18 Final Rendering.
```

**模板4 — Nike/运动品牌广告**
```
A high-energy vertical [BRAND] fashion campaign. Athletic [SUBJECT] mid-jump dynamic airborne pose. Face obscured by clean blur block. Wears [OUTFIT: cropped iridescent windbreaker/holographic leggings/chunky sneakers] with visible [BRAND] logos. Enormous glowing typography "[BRAND]" across upper half. Phrase "[COLLECTION_NAME]" in bold with glitch scanline effects. Saturated [COLORS] with strong bloom, lens flares, chromatic aberration. Sweeping light trails around body. Premium sportswear advertising, hyperreal retouching, dramatic rim lighting. Bottom: "[TAGLINE]" / "[COLLECTION_NAME]" + logo. Exactly [N] visible logos total.
```

**模板5 — 种子包装幻想花园**
```
Epic 3D scene: a weathered seed packet lying open on a potting bench, its illustration erupting into the garden it describes. [PLANT] growing at full scale from the paper, roots visible through packet base pushing into soil. [DETAIL_LEFT] in full bloom, [DETAIL_RIGHT] mid-growth. Tiny [INSECT] hovering at correct scale. Written instructions manifest: "sow in spring" becomes actual spring light, "full sun" becomes a single shaft hitting tallest bloom. Scattered seeds each showing germination stages. Packet's torn top edge becomes a treeline. Tilt-shift DOF, greenhouse morning light.
```

**关键词库**：cinematic, editorial, luxury campaign, surreal, hyper-realistic, premium, monumental, avant-garde, tilt-shift, volumetric

---

## 三、人像与摄影类

**白话文映射**：街拍 → 街头人像 | 胶片感/复古 → 胶片风格 | 赛博朋克 → 赛博朋克时尚 | 水下/梦幻 → 水下人像 | 时尚杂志 → 时尚编辑 | 电影感 → 电影级人像 | 黑白极简 → 黑白艺术 | 雨夜/窗边 → 氛围叙事 | 九宫格 → 多格编辑 | CCD/老数码 → CCD闪光人像 | 旧照片修复 → 复古修复 | 墨刻蚀/版画 → 蚀刻人像 | 3D卡通 → 3D角色渲染 | 运动饮料风 → 暗调运动人像 | 手办/模型 → 收藏级人偶写真

**模板1 — 街拍人像**
```
[FILM_STOCK: 35mm/medium format] photography, [LOCATION]. [SUBJECT], wearing [OUTFIT], [POSE] against [BACKGROUND]. Natural+artificial light mixing, subtle film grain, detailed skin texture. [MOOD], candid composition. [COLOR_PALETTE], [CAMERA_ANGLE], shallow DOF.
```

**模板2 — 电影感人像**
```
Cinematic [TIME: golden hour/twilight] portrait, [SUBJECT], [ACTION]. Backlit hair forming halo, [LENS: 85mm/135mm telephoto], shallow DOF. Editorial style reminiscent of [REFERENCE: Vogue/Vanity Fair]. [COLOR_GRADING], high contrast, film grain.
```

**模板3 — 赛博朋克人像**
```
Futuristic portrait, [SUBJECT], wearing [OUTFIT: transparent neon jacket/holographic clothing], glowing [COLOR] signs in background. Deep [COLOR: teal/cyan/purple] background, cyberpunk aesthetic. Neon highlights, high contrast, moody.
```

**模板4 — 日系负片/胶片人像**
```
Japanese film cross-processing effect, [SETTING: rooftop summer day/night street]. [SUBJECT] wearing loose [CLOTHING], holding [PROP: condensation-covered drink]. Relaxed pose, memory-like realism. [LIGHTING: soft sunlight/fluorescent], muted pastel tones, film grain, nostalgic.
```

**模板5 — CCD老数码相机闪光人像**
```
A hyper-photorealistic shot, ultra-detailed facial features, visible pores, natural skin texture, dewy skin, glass-skin makeup, glossy lips, aegyosal, pink blush, high identity consistency. Old CCD digital camera aesthetic: direct flash, visible grain, slight overexposure, cool-neutral white balance, slight motion blur, candid composition. Loose romantic updo; [OUTFIT: delicate off-shoulder silk]; pastel floral bedding background; horizontal close-up; shallow DOF. Negative: over-smoothed skin, plastic texture, HDR, stiff pose.
```

**模板6 — 黑白蚀刻版画人像**
```
A black-and-white hand-drawn portrait in detailed pen-and-ink crosshatching on textured white paper. [SUBJECT], [COMPOSITION: seated/candid]. Render as monochrome etched illustration with dense fine-line hatching, engraved shadows, crisp contour lines. Plain light paper texture background, vertical portrait crop. No color.
```

**模板7 — 复古旧照片修复/做旧**

修复版：
```
A restored vintage family snapshot, [SCENE]. Warm nostalgic color cast, gentle film softness, subtle grain, look of carefully repaired old printed photograph. Preserve realistic skin tones, natural posture. Square crop, centered, shallow DOF, authentic analog photo texture.
```

做旧版：
```
A heavily damaged old family snapshot in faded black and white with sepia cast, worn physical photograph scanned straight-on. [SCENE]. Severely deteriorated: extensive scratches, creases, emulsion damage, stains, peeling, heavy white abrasion across bottom. Authentic mid-20th-century vernacular photo, low contrast, soft focus, aged paper texture.
```

**模板8 — 暗调运动风人像（Gatorade风格）**
```
A dramatic high-contrast studio portrait of a [SUBJECT] in premium sports drink advertisement style. Tight head-and-shoulders crop. [HAIR], rugged [FACIAL_HAIR], dark zip-up athletic jacket. Almost entirely black background, extremely low-key lighting, subtle rim light catching contours while most features swallowed by shadow. Monochrome or near-monochrome, deep blacks, muted highlights, cinematic contrast, gritty texture. Vertical, no text, no logo.
```

**模板9 — 水下梦幻人像**
```
A dreamy surreal portrait of [SUBJECT] standing underwater in ethereal space, mid-thigh up. Flowing sleeveless [COLOR] dress dissolving into translucent water and shimmering fragments. [HAIR] streaming sideways as if suspended. Face obscured by soft blur block. Surround with about [N] small translucent fish swimming at multiple depths. Soft pastel background with faint handwritten script texture, whimsical doodles (hearts, stars, squiggles). Prismatic rainbow refractions, glossy caustic highlights. Delicate, magical, high-key lighting, gentle contrast.
```

**模板10 — 多格/接触印相拼贴（16宫格）**
```
A 16-photo nostalgic contact sheet collage in dreamy film photography style. Soft blur, slightly underexposed, candid [THEME: youthful romance/couple]. Flash snapshots mixed with ambient dusk light, subtle grain, sentimental mood. Two subjects, early 20s, faces obscured by soft blur blocks. 4×4 grid with thin white dividers. Each square: different moment from [TIMEFRAME]. Varied framing, natural imperfection, casual amateur photography. 35mm point-and-shoot feel, shallow focus, motion blur, bloom around lights. Muted blues, warm tungsten yellows, charcoal shadows.
```

**关键词库**：35mm film, medium format, film grain, golden hour, cross-processing, CCD aesthetic, direct flash, bokeh, rim light, high contrast, muted tones, nostalgic, candid, editorial, tilt-shift, anamorphic, volumetric god rays

---

## 四、海报与插画类

**白话文映射**：城市/旅游海报 → 城市宣传海报 | 电影海报 → 电影风格 | 美食地图 → 手绘地图 | 菜谱 → 食谱海报 | 科普/百科 → 科普信息图 | 活动海报 → 活动宣传 | 中国风/国潮 → 新中式海报 | 涂鸦速写 → 涂鸦风格 | 暗黑史诗 → 概念海报 | 时间轴/人物 → 信息图海报 | 时尚编辑 → 时尚海报 | 产品重新设计 → 广告重设计 | SFC/复古游戏 → 游戏复古海报 | 轮廓宇宙/叙事海报 → 轮廓宇宙 | 健身/运动海报 → 运动品牌海报 | 超现实/星云 → 超现实插画

**模板1 — 城市宣传海报（S型构图）**
```
A striking [CITY] city promotional poster with [MOOD] mood, bold contemporary design. Clean off-white textured background, large negative space. [FOREGROUND: miniature figure/small boat] in lower right [ACTION]. The [MOTION: wake/ribbon] sweeps upward in dynamic calligraphic curve, transforming into dreamlike hand-painted panorama of [CITY] with [LANDMARKS]. Soft [TIME] light, [COLOR_ACCENT] accents, layered depth. Typography: "[HEADLINE]" with vertical slogan "[TAGLINE]". 9:16.
```

**模板2 — 手绘美食地图**
```
A hand-drawn style city food map for [CITY]. Bird's-eye simplified map, cute hand-drawn feel. [N] exquisite mini-illustrations of food spots: [FOOD_SPOTS], each ~5% of map, handwritten notes. Border: [DECORATION]. Bottom-right: compass + legend. Top-left: "[TITLE]" in chubby hand-drawn decorative letters. [MEDIUM: watercolor + colored pencil] texture, [COLORS], 1:1.
```

**模板3 — 科普百科信息图**
```
High-quality vertical science infographic on [THEME]. Not a poster—a modular infographic combining illustrated handbook + encyclopedia + information structure + collectible feel. Includes: beautiful theme hero visual, close-up detail views, rounded-corner modular info zones, clear heading hierarchy, concise encyclopedic content, visual scoring or Top 5. Light clean background, soft palette, light shadows, delicate icons, clean typography. High info density without crowding. Publishable, collectible, series-producible.
```

**模板4 — 暗黑史诗概念海报**
```
Top-tier dark epic concept poster on [THEME]. Auto-adapt: core subject, central bearing structure (throne/altar/ruins), environment (cave/temple/abyss), light from above (moonlight/divine light), symbolic elements (skulls/emblems/runes), color system, typography. Must have: darkness, epic quality, oppressive atmosphere, ritualistic feel, cinematic completion. Maximum detail density, ultra HD, print-grade.
```

**模板5 — 新中式水墨海报**
```
New Chinese ink wash landscape poster, vertical 9:16, Eastern minimalist aesthetic, large negative space, theme: [THEME]. Watercolor ink textures, soft mist, calligraphic elements, red seal stamp, elegant Chinese typography. Paper texture background.
```

**模板6 — 可替换品牌广告重设计**
```
Redesign this product advertisement from a professional designer's perspective. Apply current trends, target audience-aligned refined design. [PRODUCT] as hero, [STYLE] aesthetic.
```

**模板7 — 时尚编辑海报（服装广告）**
```
A clean editorial fashion advertisement poster on a pale [COLOR] studio background with glossy reflective floor. Vertical minimal composition. Oversized bold white condensed typography "[HEADLINE]" behind subject. Small branding "Designed by [NAME]" in corner. Centered: oversized [GARMENT] standing like sculptural object, [FABRIC_DETAILS], neck label [BRAND]. [MODEL] leaning against giant garment, matching outfit, calm detached attitude, face obscured. Bottom: "[TAGLINE_1]" / "[TAGLINE_2]". Premium conceptual campaign, crisp studio lighting, surreal scale contrast.
```

**模板8 — 轮廓宇宙叙事海报**
```
请根据【主题：[THEME]】自动生成一张高审美的"轮廓宇宙/收藏版叙事海报"。AI 根据主题自选最契合、最有象征意义的主轮廓载体——建筑、门、塔、侧脸、眼睛、羽翼、面具、镜面、王座、圆环、裂缝、光幕、几何结构等。让完整的主题世界自然生长在主轮廓之中。风格融合收藏版电影海报构图、高级叙事型视觉设计、梦幻水彩质感与纸张印刷品气质。色彩统一、克制、耐看、低饱和。第一眼有主题识别度和轮廓记忆点，第二眼有完整叙事世界，第三眼仍有细节和余味。9:16 竖版。
```

**模板9 — 超现实锦鲤星云插画**
```
A surreal cosmic illustration where a school of vibrant koi fish swim through a deep space nebula. The fish bodies are painted in traditional Japanese art style with visible brushstrokes, but they swim among stars, planets, and colorful gas clouds. Their scales reflect starlight in prismatic colors. One massive golden koi dominates the center, its tail dissolving into stardust. Smaller koi orbit around it like planets. Deep indigo and purple space background with magenta and teal nebula clouds. Traditional Japanese painting meets space photography. Dreamlike, meditative, awe-inspiring. 4K, ultra-detailed, fine art print quality.
```

**模板10 — 健身运动品牌海报拼贴**
```
Create a high-end fitness boxing poster in a 3-panel collage layout. Top panel: [ATHLETE] wearing [COLOR] boxing outfit leaning confidently against a worn heavy punching bag. Studio background with large bold typography "[HEADLINE]". Clean minimal lighting. Bottom left panel: close-up portrait, slight sweat, sharp jawline, focused expression. Bottom right panel: full-body action pose throwing a punch, dynamic stance, strong posture. Overall: premium fitness brand campaign, dramatic studio lighting, soft shadows, high contrast, ultra realistic, minimal color palette, cinematic photography, 4K quality.
```

**关键词库**：9:16, double exposure, S-curve, negative space, hand-drawn, watercolor, ink wash, editorial layout, typographic, infographic, collection-grade, print-ready, modular, silhouette universe, surreal cosmic, 3-panel collage, narrative poster, brand campaign

---

## 五、角色设计类

**白话文映射**：角色设定 → 设定资料卡 | 三视图 → 角色三视图 | 动漫/游戏角色 → 概念艺术 | 表情变化 → 表情集 | GalGame → 角色介绍页 | 机甲/赛博 → 机甲概念 | 像素养成 → 像素游戏概念 | 角色海报 → 关键视觉 | 游戏卡牌/资料卡 → 游戏角色卡 | 吉祥物品牌 → 品牌识别文档（见广告创意模板3）

**模板1 — 角色设定资料卡**
```
Based on this character and background, create an official-style character reference sheet. Include: three-view drawings (front/side/back), facial expression variations, outfit/equipment decomposition with detailed parts, color palette, brief world-building description. Organized layout, white background, illustration style, 16:9. High resolution, professional concept art style.
```

**模板2 — 机甲角色概念**
```
A mecha [TYPE: girl/boy/warrior], [AGE] appearance, [SKIN] smudged with [DIRT], sharp [EYE_COLOR] eyes with glowing HUD reticles, [HAIR_STYLE] [HAIR_COLOR] whipping in wind. Matte gunmetal exoskeleton armor on shoulders/forearms/shins, exposed hydraulic pistons, chest rig with glowing cyan coolant lines, oversized [JACKET] half slipping off shoulder. Massive [WEAPON] resting on shoulder, dog tags at collar. Standing off-center on rusted steel platform jutting over dark water, [POSE: weight shifted/defiant stare], steam venting from back thrusters. Vast derelict [SETTING: sea-city/space station] at dusk. Moody low-key lighting, cold ambient + warm backlight, volumetric god rays. 35mm anamorphic lens, cinematic anime key visual, painterly digital illustration with crisp line art. Desaturated palette of [COLORS]. 16:9.
```

**模板3 — 角色关键视觉海报**
```
Character promotional poster "[NAME]", vertical key visual 9:16. Upper half: most recognizable element as dominant oversized visual silhouette. Middle-lower: full character as secondary subject. Inside silhouette + around character: double-exposure collage narrative with scenes, symbolic imagery, supporting elements blended into mist and ink wash. Continuous flowing visual line top to bottom. Large negative space, ink diffusion, soft blurring, fragmented transitions. Eastern aesthetics, cohesive, refined, restrained.
```

**模板4 — 混沌笔记抽象角色艺术**
```
Art where a character's face emerges from a collection of chaotic handwritten notes and symbols. White paper with black ink: dense handwritten memos, formulas, symbols, random lines. Red ink accents (lines, fills, marker blocks). Analog notebook doodle texture. Black ink density concentrates at "character face" position—face emerges from chaos through gradation and arrangement. Face not photorealistic, formed by fragments. Monochrome + red accents only. No direct portrait drawing, no digital geometry, no CG feel.
```

**模板5 — 游戏风格角色资料卡**
```
Create a [GAME_STYLE: Persona 5/Genshin Impact/Honkai Star Rail] style character reference card for [CHARACTER]. White/clean background with bold graphic design elements in [COLOR_SCHEME]. Include: full-body character art in dynamic pose, name in stylized font, [FACTION/ARCANA] symbol, stats radar chart, weapon/talent type with small icon, brief character description text box, age, height, role. Clean organized layout with sharp geometric shapes, premium game UI aesthetic. 16:9 horizontal format.
```

**关键词库**：concept art, character reference sheet, three-view, color palette, world-building, painterly digital, crisp line art, key visual, silhouette, double exposure, expression sheet, turnaround, game UI aesthetic, stats chart, character card

---

## 六、UI与社交媒体类

**白话文映射**：UI设计/界面 → UI设计系统 | APP/网页 → 移动端UI | 直播界面 → 直播UI | 故事板/分镜 → 故事板 | 小红书图文 → 社交模板 | 个人形象/穿搭 → 形象分析 | GRWM/流程 → 流程九宫格 | YouTube缩略图 → 视频缩略图 | 游戏界面/HUD → 游戏UI | 情侣拼贴/回忆 → 接触印相拼贴 | 真实+动漫混搭 → 混合现实 | 汽车社交海报 → 品牌社交图 | 食品广告图 → 食品海报

**模板1 — UI设计系统**
```
Generate a complete UI design system in [STYLE: cyberpunk/dark mode/minimalist/glassmorphism]. Include: web dashboard, mobile app screens, cards, form controls, buttons, navigation, typography scale, color palette. [STYLE_SPECIFICS: neon purple/blue/pink, dark backgrounds, glowing accents]. Clean organized, 16:9.
```

**模板2 — 视频/直播缩略图（YouTube风格）**
```
A bold [PLATFORM: YouTube/TikTok] thumbnail, 16:9 widescreen, high contrast, dramatic style. Dark futuristic background with glowing holographic screens and cyber interface elements. [VISUAL_ELEMENTS: central hub/brand regions/energy arrows]. [PRESENTER: young person, waist up, [HAIR], plain [COLOR] shirt with printed text, presenter pose], face obscured by soft rectangular blur. Huge distressed bold headline "[HEADLINE]" across top. Second line "[SUBHEADLINE]" in bold [COLOR]. Wide banner with massive text "[BOTTOM_TEXT]". Palette: black, electric blue, gold, magenta, neon white. Intense contrast, thumbnail readability.
```

**模板3 — 游戏风格UI叠加**
```
A hyper-detailed comedic [GAME_STYLE: Japanese arcade fighting game] screenshot, real-world photo aesthetic with game UI overlaid. Wide 16:9. [BACKGROUND: recognizable real location]. Foreground: [N] people in [OUTFIT], split into 2 teams, frozen action poses like fighting game. Faces anonymized. Floating labels with levels and names. Full game HUD with glossy interface: stage title bar, timer, team headers with HP/SP/BURST meters, skill menu with costs, item menu with counts, quest panel, mini-map, controller prompts. Dramatic saturated lighting, crisp detail, ridiculous but believable crossover.
```

**模板4 — 真实场景+动漫角色混合（Izakaya/露营）**
```
A candid indoor photo in mixed anime-realistic style. [SETTING: cozy Japanese izakaya/winter camping tent]. [SUBJECTS] at [TABLE/HEATER], [POSES]. Replace only the people with clean natural-looking anime characters while keeping the environment photorealistic and unchanged. [DETAILED_PROPS and TABLE_ITEMS]. Warm lighting, everyday atmosphere, documentary realism, mixed-media look of anime composited believably into real photo.
```

**模板5 — 品牌社交海报（BMW/汽车风格）**
```
A 4:5 vertical social poster, 8K print quality. Use the [PRODUCT] from reference as main subject, background structure from reference, but transform into [BRAND] themed design. Replace all backgrounds with flat high-saturation [BRAND_COLOR]. Smooth gradient top to bottom. Subtle grain 2-3%, faint rectangular overlays. Same [PRODUCT] from reference, changing only [FINISH: matte/metallic]. Same camera angle, position slightly right of center. Typography: "[BRAND]" ultra condensed bold sans-serif. Secondary: "[MODEL_NAME]" thin wide tracking. Logo centered above. Editorial block: headline, body copy about [VALUES]. Specs: [KEY_SPECS]. Clean studio lighting, sharp controlled highlights, deep contrast.
```

**模板6 — 16宫格回忆拼贴**
```
A 16-photo nostalgic contact sheet collage in dreamy film photography. Soft blur, slightly underexposed, candid [THEME]. Flash mixed with ambient dusk light, subtle grain, sentimental. Two subjects, early 20s, faces obscured by blur blocks. 4×4 equal square grid, thin white dividers. Each square: different moment. Varied framing, natural imperfection, 35mm point-and-shoot feel, shallow focus, motion blur, bloom around lights. Muted blues, warm tungsten, dark greens, charcoal shadows. High-resolution with authentic analog softness.
```

**模板7 — 动漫主题缩略图（BL/CP向）**
```
A bright polished anime-style promotional thumbnail, [MOOD: summer romance]. Split composition: large typography left, characters right. Left: layered translucent panels with soft glow on [COLOR] background. Large elegant serif "[TITLE_1]" in gradient, "[TITLE_2]" in contrasting gradient below. [N] lines of Japanese text. Decorative star glints, diagonal light streaks, dotted texture, underline swoosh. Right: [N] anime characters from waist up, [POSES: leaning casually together], [OUTFITS], [ACCESSORIES]. Luminous [COLOR] palette, soft sunlight, lens flare, bokeh, faint cityscape background. Clean social-media header aesthetic.
```

**关键词库**：UI mockup, design system, dashboard, storyboard, grid layout, social media template, thumbnail, contact sheet, film photography collage, mixed reality, HUD overlay

---

## 七、创意实验类

**白话文映射**：填色画/数字油画 → 数字油画 | 品牌分析 → 品牌拆解 | 食物解剖 → 博物学解剖 | 时间轴 → 时间轴信息图 | 剪贴簿/mini me → 治愈剪贴簿 | 风格转换 → 角色转换 | 图鉴/科学艺术 → 博物学图鉴 | 云朵联想 → 涂鸦联想 | 动画短片流程 → 动画流水线 | 四季眼部/季节特写 → 四季眼瞳 | 四格漫画/漫画 → 四格漫画 | 古法编程/博物馆 → 复古卡通

**模板1 — 数字油画转换**
```
Convert the reference image into a paint-by-numbers template. A4, 300 DPI. Pure black and white line art with numbers in each region. Color legend at bottom with numbered swatches. Maximum 14 colors. Clean, printable, hobby craft style.
```

**模板2 — 博物学食物解剖**
```
A natural history style anatomical study of [FOOD]. Half preserved intact, half dissected in cross-section revealing internal structure. Black velvet background. Handwritten style labels identifying structural names and compositional data. Scientific yet artistic, vintage natural history plate aesthetic.
```

**模板3 — 云朵涂鸦联想**
```
Based on the shape of the [SUBJECT: clouds] in the image, identify what object, animal, or person they most resemble. Do not change the original image; instead, draw that object/animal/person over the original image in a [STYLE: doodle] style.
```

**模板4 — 宫崎骏风格动画短片流水线**
```
Given a story concept, generate a complete [STYLE: Miyazaki-style] animated short film: write a 30-shot script → generate watercolor storyboard images (gpt-image-1) → plan SOFT/HARD transitions → produce video clips with first/last-frame binding → synthesize original ambient piano score → stitch everything into final MP4 with music.
```

**模板5 — 四季眼部特写**
```
以眼部特写图片为基础，生成 3:4 的四屏构图超写实眼部特写，四屏按春夏秋冬上下排序。
第一屏（春）：眼眸中带着绽粉樱色美瞳，睫毛缀满迷你春花，脸颊散落樱瓣与黄蕊小花，粉蝶萦绕眉眼，浅金发丝轻垂，画面中央"SPRING"白色艺术字，光影柔和，色彩粉嫩治愈。
第二屏（夏）：眼眸中带着清荷色美瞳，睫毛饰以粉莲与绿荷，脸颊挂着晶莹水珠，蜻蜓轻绕，画面中央"Summer"白色艺术字，光影通透流光感，色彩清透凉爽。
第三屏（秋）：眼眸中带着金黄红相间美瞳，睫毛饰以橙红枫叶，脸颊散落金红秋叶，橙蝶翩跹眉眼间，画面中央"AUTUMN"白色艺术字，光影暖金流光，色彩浓郁温暖。
第四屏（冬）：眼眸中带着雪花蓝色美瞳，睫毛覆满冰晶雪片，脸颊散落白色雪花与红色腊梅，银白蝴蝶翩跹眉眼，画面中央"WINTER"白色艺术字，光影冷冽蓝白流光，色彩清透纯净。
整体呈现梦幻眼眸四季交替的唯美梦幻治愈画面。
```

**模板6 — 四格漫画（Yon-koma）**
```
私があなたをどんなふうに扱ってきたか、4コマ漫画風に描いてください。まずは800字くらいのプロットをテキストで出して、私が「描いて」と言ったらプロットに沿った4コマ漫画を描いてください。
```
> 通用版：
> ```
> Create a 4-panel yon-koma manga about [THEME]. Each panel shows progressive narrative: Panel 1: [SETUP], Panel 2: [DEVELOPMENT], Panel 3: [TWIST], Panel 4: [PUNCHLINE]. Clean manga art style, black and white with screentones, expressive character faces, speech bubbles with Japanese text. Vertical 4-panel layout, 1:3 aspect ratio.
> ```

**模板7 — 古法编程博物馆卡通**
```
在计算机博物馆里，一个程序员在展厅中央，正在演示 [LANGUAGE: C语言/Python/汇编] 编程，很多参观者在围观，屏幕上的代码清晰可见。旁边的牌子写着："古法编程，现场表演"。2D 卡通画风，16:9。
```

**关键词库**：anatomical study, deconstruction, paint-by-numbers, natural history, archive plate, cross-section, timeline, creative transformation, doodle overlay, animation pipeline, storyboard, seasonal series, four-panel comic, 2D cartoon, yon-koma, museum cartoon, eye close-up

---

## 通用提示词增强技巧

### 摄影增强词
- **画质**：8K, ultra-detailed, photorealistic, hyper-realistic, CGI render, Unreal Engine 5
- **镜头**：35mm, 50mm, 85mm, 135mm, anamorphic, wide-angle, macro, telephoto, tilt-shift
- **光影**：golden hour, blue hour, soft diffused, dramatic, low-key, high-key, rim light, volumetric god rays, direct flash (CCD look), lens flare, chromatic aberration
- **景深**：shallow depth of field, bokeh, deep focus, tilt-shift, soft blur
- **质感**：film grain, matte texture, glossy reflections, brushed metal, condensation droplets, paper grain, wet specular highlights, screen print, cross-hatching
- **色彩**：muted, desaturated, vibrant, monochrome, sepia, warm tones, cool tones, technicolor, pastel, neon, high-contrast, cross-processed

### 绘画增强词
- **风格**：watercolor, gouache, ink wash, colored pencil, oil painting, digital painting, hand-drawn, sketch, cel shading, painterly, anime rendering
- **笔触**：loose strokes, defined contours, cross-hatching, dry brush, visible brushstrokes, bold outlines
- **质感**：paper grain, canvas texture, screen print, rough edges, vintage parchment, fine-line hatching, engraved shading

### 设计增强词
- **排版**：editorial layout, typographic, clean hierarchy, grid system, negative space, modular, bold condensed sans-serif, elegant serif, spaced uppercase
- **精度**：print-ready, collection-grade, professional commercial, high-fidelity, 4K, 8K
- **构图**：S-curve, double exposure, 9:16 vertical, 1:1 square, 16:9 widescreen, three-quarter angle, low angle, bird's-eye, macro close-up

### 参数化占位符（来自项目案例）
格式 `{argument name="参数名" default="默认值"}`：
- `{argument name="product" default="香水"}` → 产品
- `{argument name="brand" default="CHANEL"}` → 品牌
- `{argument name="style" default="赛博朋克"}` → 风格
- `{argument name="city" default="成都"}` → 城市
- `{argument name="hair color" default="silver-lilac"}` → 发色
- `{argument name="color theme" default="pastel lavender"}` → 主题色
- `{argument name="character name" default="Misha"}` → 角色名

---

## 输出格式

```
### 🎯 场景匹配：[类别名称]
**你的需求**：[一句话总结]

**专业提示词（英文）**：
[完整英文提示词]

**提示词说明**：
- 核心要素：[关键元素]
- 风格特点：[风格说明]
- 可调参数：[可替换参数]

**使用建议**：[1-2句技巧]
```

## 经验规则

1. **英文输出**：GPT-Image-2 对英文提示词响应最佳
2. **先粗后细**：模糊时先给方向模板，再根据反馈细化
3. **参数暴露**：变量用 `[PLACEHOLDER]` 标记
4. **风格一致**：不混用写实和抽象词汇
5. **按需组合**：跨类别灵活组合
6. **精确计数**：项目案例中常用 `exactly N visible` 精确控制元素数量
7. **遮脸处理**：需要隐私/匿名时用 `soft rectangular blur block centered over the face`
8. **JSON 结构化**：复杂布局可用 JSON 描述分区和元素
