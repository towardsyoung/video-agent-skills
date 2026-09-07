# 《中国白》资产生产包与 Seedance 2.5 视频提示词

## 执行假设

- 目标模型：Seedance 2.5，参考生视频模式。
- 平台参数：9:16 竖屏；分辨率、帧率和音频开关按当前平台可用选项设置。
- 成片类型：真人历史文化短片，写实电影质感，不做仙侠化、神像发光或过度神圣化处理。
- 叙事视觉：当代使用克制、洁净的中性色；明代使用自然窗光、泥土与木材质感；窑火段以深炭黑、温润瓷白和窑火橙形成对照。
- 所有 `@tag` 均为建议标签，上传素材后必须替换或确认成平台真实标签。
- “何朝宗”“Blanc de Chine”和片尾字幕建议制作透明底文字资产或后期叠加；视频模型只负责留出稳定构图和文字区域。

## 总时长与视频组

| 视频组 | 原片时间 | 时长 | 内容 |
|---|---:|---:|---|
| 1 | 00:00–00:16 | 16s | 当代展厅、观音像、女孩提问、印款转场 |
| 2 | 00:16–00:42 | 26s | 赶窑、何朝宗拦坯、削去三指 |
| 3 | 00:42–01:00 | 18s | 重塑手掌、工艺动作蒙太奇、阿泉追问 |
| 4 | 01:00–01:18 | 18s | 逆光检视、手指舒展、送窑 |
| 5 | 01:18–01:47 | 29s | 入窑、烧成、守火 |
| 6 | 01:47–02:11 | 24s | 开窑、验手、落款、启程 |
| 7 | 02:11–02:30 | 19s | 中国白远行历史蒙太奇 |
| 8 | 02:30–02:48 | 18s | 当代工坊、女孩接泥、手势传承 |
| 9 | 02:48–02:55 | 7s | 德化群山、古窑、瓷像、片尾 |
| **合计** | **00:00–02:55** | **175s** |  |

## 自动提取资产清单

### 角色与群体

| 建议标签 | 标签状态 | 名称 | 状态 | 首次出镜 | 使用范围 |
|---|---|---|---|---|---|
| `@char_girl_modern_base` | 建议标签，上传后确认 | 小女孩 | 当代基础状态 | 第1场 | 视频组1、8 |
| `@char_ceramist_modern_base` | 建议标签，上传后确认 | 年轻瓷艺师 | 当代基础状态 | 第1场 | 视频组1、8 |
| `@char_he_chaozong_base` | 建议标签，上传后确认 | 何朝宗 | 明代作坊基础状态 | 第2场 | 视频组2–6 |
| `@char_he_chaozong_firelit` | 建议标签，上传后确认 | 何朝宗 | 守窑、火光映面 | 第4场 | 视频组5 |
| `@char_aquan_base` | 建议标签，上传后确认 | 徒弟阿泉 | 明代基础状态 | 第2场 | 视频组2–6 |
| `@char_aquan_firelit` | 建议标签，上传后确认 | 阿泉 | 守火、汗湿、疲惫 | 第4场 | 视频组5 |
| `@char_kiln_worker_base` | 建议标签，上传后确认 | 报信窑工 | 急促赶来 | 第2场 | 视频组2 |
| `@crowd_ming_kiln_workers` | 建议标签，上传后确认 | 明代窑工群体 | 赶窑劳动状态 | 第4场 | 视频组5 |
| `@crowd_modern_artisans` | 建议标签，上传后确认 | 当代德化工匠群体 | 工坊劳动状态 | 第7场 | 视频组8 |
| `@crowd_trade_hands` | 建议标签，上传后确认 | 海外持瓷之手 | 南洋、波斯、欧洲三组手部 | 第6场 | 视频组7 |

### 场景

| 建议标签 | 标签状态 | 名称 | 状态 | 首次出镜 | 使用范围 |
|---|---|---|---|---|---|
| `@loc_dehua_gallery_modern` | 建议标签，上传后确认 | 当代德化白瓷展厅 | 暗场、展柜灯开启 | 第1场 | 视频组1 |
| `@loc_he_workshop_ming_day` | 建议标签，上传后确认 | 明代何朝宗作坊 | 日间自然窗光 | 第2场 | 视频组2–4 |
| `@loc_dragon_kiln_fire` | 建议标签，上传后确认 | 明代德化龙窑 | 封窑、旺火、夜色 | 第4场 | 视频组5 |
| `@loc_dragon_kiln_dawn_open` | 建议标签，上传后确认 | 德化龙窑窑口 | 黎明、开窑热气 | 第5场 | 视频组6 |
| `@loc_dehua_mountain_route_ming` | 建议标签，上传后确认 | 明代德化山路 | 清晨、挑夫下山 | 第5场 | 视频组6 |
| `@loc_river_quanzhou_trade_route` | 建议标签，上传后确认 | 江流至泉州港 | 竹筏、商船、海面 | 第5–6场 | 视频组6、7 |
| `@loc_southeast_asia_trade` | 建议标签，上传后确认 | 南洋贸易空间 | 温湿港口室内 | 第6场 | 视频组7 |
| `@loc_persian_trade` | 建议标签，上传后确认 | 波斯贸易空间 | 暖色石墙、纹样织物 | 第6场 | 视频组7 |
| `@loc_european_collection` | 建议标签，上传后确认 | 欧洲收藏室 | 深色木柜、天鹅绒 | 第6场 | 视频组7 |
| `@loc_overseas_museum` | 建议标签，上传后确认 | 海外博物馆 | 玻璃柜、聚光灯 | 第6场 | 视频组7 |
| `@loc_dehua_workshop_modern` | 建议标签，上传后确认 | 当代德化瓷艺工坊 | 窑火、自然工作光 | 第7场 | 视频组8 |
| `@loc_dehua_mountains_misty` | 建议标签，上传后确认 | 德化群山 | 雾气、清晨 | 尾声 | 视频组9 |
| `@loc_ancient_kiln_ruins` | 建议标签，上传后确认 | 古窑址残壁 | 雾中短暂显现 | 尾声 | 视频组9 |

### 道具、瓷像状态与文字资产

| 建议标签 | 标签状态 | 名称 | 状态 | 首次出镜 | 使用范围 |
|---|---|---|---|---|---|
| `@prop_guanyin_finished` | 建议标签，上传后确认 | 德化白瓷观音像 | 完整成瓷、乳白微暖 | 第1场 | 视频组1、6、9 |
| `@prop_guanyin_clay_tight_hand` | 建议标签，上传后确认 | 观音瓷坯 | 未烧、右手微握、三指不理想 | 第2场 | 视频组2、3 |
| `@prop_guanyin_clay_open_hand` | 建议标签，上传后确认 | 观音瓷坯 | 未烧、五指舒展 | 第3场 | 视频组4、5 |
| `@prop_guanyin_fired_hot` | 建议标签，上传后确认 | 观音瓷像 | 刚出窑、仍有热气 | 第5场 | 视频组6 |
| `@prop_ming_tools` | 建议标签，上传后确认 | 明代瓷塑工具组 | 竹刀、刮刀、湿布、木筒 | 第2场 | 视频组2–4 |
| `@prop_saggar` | 建议标签，上传后确认 | 匣钵 | 耐火陶质、上下盖 | 第4场 | 视频组5、6 |
| `@prop_firewood` | 建议标签，上传后确认 | 窑柴 | 干燥劈柴、带树皮 | 第4场 | 视频组5 |
| `@prop_he_stamp` | 建议标签，上传后确认 | 何朝宗印章 | 小型方章、阴刻字模 | 第5场 | 视频组6 |
| `@prop_shipping_crate` | 建议标签，上传后确认 | 裹布木箱 | 明代运输木箱 | 第5场 | 视频组6、7 |
| `@prop_trade_porcelain_set` | 建议标签，上传后确认 | 海外贸易瓷器组 | 茶盏、瓷瓶、小像 | 第6场 | 视频组7 |
| `@prop_navigation_map` | 建议标签，上传后确认 | 古代航海图 | 羊皮纸、墨线航路 | 第6场 | 视频组7 |
| `@prop_white_clay_lump` | 建议标签，上传后确认 | 细白瓷泥 | 掌心大小、湿润细腻 | 第7场 | 视频组8 |
| `@text_he_chaozong_mark` | 建议标签，后期叠加 | “何朝宗”印款 | 阴刻篆意中文 | 第1场 | 视频组1、6 |
| `@text_blanc_de_chine` | 建议标签，后期叠加 | “Blanc de Chine” | 手写英文 | 第6场 | 视频组7 |
| `@text_final_titles` | 建议标签，后期叠加 | 片尾字幕 | 两行中文 | 尾声 | 视频组9 |

## 全局视觉标准

| 项目 | 内容 |
|---|---|
| 成片风格 | 真人写实历史电影、自然材料、克制表演、真实手工劳动 |
| 色彩比例 | 60% 深炭灰与泥土木色，30% 温润瓷白，10% 窑火橙 |
| 当代段落 | 洁净中性色、低饱和、细腻玻璃反射、柔和展柜光 |
| 明代作坊 | 木、泥、灰浆墙、自然窗光、空气中的细微泥尘 |
| 龙窑段落 | 窑火为唯一强暖光源，人物大面积处于阴影侧 |
| 白瓷原则 | 乳白微暖、薄胎透光、凝脂而非塑料、玉润而非自发光 |
| 摄影原则 | 稳定构图、3/4 角度优先、手部工艺细节使用独立特写 |
| 声音原则 | 无背景音乐；使用窑火、竹刀、泥浆、木柴、脚步、热气和环境底噪 |
| 文字原则 | 只出现剧本要求的印款、英文名和片尾字幕；优先后期叠加 |

**图像风格前缀：**

```text
Photorealistic historical cinema, restrained natural color, tactile clay, wood, linen and porcelain surfaces, realistic human skin, quiet documentary observation, soft physical light falloff, subtle organic grain, precise hands and tools, culturally grounded Ming-dynasty Dehua craft environment.
```

**视频风格前缀：**

```text
Photorealistic live-action historical film with restrained performance, tactile physical materials, natural weight and inertia, precise craft gestures, stable identities, coherent spatial geography, subtle organic grain, natural colors, no decorative fantasy effects and no unrequested text.
```

## 角色资产生成提示词

### 小女孩｜`@char_girl_modern_base`

**平台参数：** 角色图；16:9；2K；若平台支持身份锁定则创建并保存角色 ID。

```text
Three studio photographs of the same real nine-year-old Chinese girl arranged as one clean film casting sheet on a flat neutral mid-grey backdrop. The largest panel is a head-and-shoulders portrait in three-quarter view: a small oval face, softly rounded cheeks, straight dark brows, clear dark-brown eyes with moist natural catchlights, a short black bob tucked behind one ear, untreated child skin and a quiet observant expression. A smaller front wardrobe-and-proportion view shows her body from neck to shoes without a head. A smaller back full-body view shows the same slim child proportions and identical simple contemporary cream cardigan, pale blue cotton shirt, charcoal skirt, white socks and plain dark shoes. Soft even working light from camera-left, neutral color, natural asymmetry, no glamour styling. The same real child, body proportions, hair silhouette and wardrobe remain consistent across all panels.
```

**固定声音档案：**

```text
"A nine-year-old Mandarin-speaking girl from Fujian. Clear soft treble, natural child breath, unhurried curiosity and precise words; when deeply absorbed she becomes quieter rather than more excited."
```

**行为主档案：**

```text
Character acting as THE GIRL. A small nine-year-old child with a light, forward center of gravity, feet often close together and shoulders slightly lifted whenever she is trying to see above adult height. Her persistent engine is careful curiosity: she studies before touching, and her whole body leans toward details that interest her while her hands remain disciplined at her sides. Vocal profile: clear soft treble, natural child breath, short direct questions, slowing and dropping in volume when wonder replaces uncertainty. Key physical habits and tics: she rises onto her toes when an object feels just beyond reach; when waiting for an adult answer, her thumb rubs the side of one index finger; when she tries to hide impatience, she presses her lips together and shifts her gaze back to the object. Her face is an attentive neutral mask that cracks into a tiny involuntary smile when she understands something through her own hands. Eye life: quick detail-to-detail saccades, natural blinks, bright living catchlights, eyes arriving at a target before her chin follows. Walking style: a light "museum step," short quiet footfalls with sudden complete stops. However, when an adult trusts her with fragile material, her shoulders lower, both palms open and every movement becomes deliberate.
```

### 年轻瓷艺师｜`@char_ceramist_modern_base`

**平台参数：** 角色图；16:9；2K；保存身份锁定。

```text
Three studio photographs of the same real Chinese female ceramic artist in her late twenties arranged as one clean film casting sheet on a flat neutral mid-grey backdrop. The largest panel is a head-and-shoulders portrait in three-quarter view: a calm narrow-oval face, defined cheekbones, warm light-brown skin, dark almond-shaped eyes with restrained catchlights, black hair tied in a low practical knot, a few natural loose strands, untreated skin with visible pores, no polished beauty retouch. A smaller front wardrobe-and-proportion view shows her body from neck to shoes without a head. A smaller back full-body view shows the same lean upright proportions and identical off-white linen work shirt, charcoal apron, straight dark trousers and flat leather shoes. Her hands are clean but show faint clay dryness around the nails. Soft even working light from camera-left, neutral color. The same real person, body proportions, hand shape, hair silhouette and wardrobe remain consistent across all panels.
```

**行为主档案：**

```text
Character acting as THE YOUNG CERAMIST. A lean woman in her late twenties with an upright but unadvertised posture, weight evenly distributed through both feet and hands trained to approach objects from below rather than grab from above. Her persistent engine is respect expressed through restraint: she gives objects and people enough time to reveal themselves. Vocal profile, if ever required: low clear mezzo, measured Mandarin, economical phrasing and a slight Fujian cadence, growing softer under emotion. Key physical habits and tics: before handling ceramic material she briefly opens and closes both hands to check tension; when choosing not to explain, she places one palm flat against a nearby surface and lets the other person keep looking; under pressure she presses her tongue once behind her upper teeth, visible only as a small jaw shift. Her default face is composed professional attention; it cracks through the eyes first when a child discovers something genuine. Eye life: slow scanning across contour and surface, occasional micro-saccades to hands and edges, unforced blinks, small living catchlights. Walking style: a grounded "workshop glide," short silent steps, hips steady, arms close to fragile objects. However, when passing clay to a beginner, her formal stillness loosens and both hands become openly protective without becoming possessive.
```

### 何朝宗｜`@char_he_chaozong_base`

**平台参数：** 角色图；16:9；2K；保存身份锁定。火光状态用局部状态资产，不重新生成基础脸。

```text
Three studio photographs of the same real Ming-dynasty Dehua porcelain master in his early fifties arranged as one clean film casting sheet on a flat neutral mid-grey backdrop. The largest panel is a head-and-shoulders portrait in three-quarter view: a lean weathered Chinese face, broad forehead, strong cheek structure, narrow attentive dark eyes with small living catchlights, faint lines from prolonged close work, a short neat moustache and sparse chin beard, black hair bound beneath a simple dark cloth headwrap, untreated skin with pores and natural asymmetry. A smaller front wardrobe-and-proportion view shows his wiry body from neck to cloth shoes without a head. A smaller back full-body view shows the same slightly forward craftsman's posture and identical undyed grey-brown cross-collar work robe, dark waist sash, rolled sleeves and clay-marked hands. Soft even working light from camera-left, neutral color. The same real person, proportions, hand structure, facial hair, headwrap and wardrobe remain consistent across all panels.
```

**固定声音档案：**

```text
"A Chinese porcelain master in his early fifties, speaking restrained Mandarin with a light Minnan cadence. Low dry baritone, slow economical phrases and clean consonants; under pressure he becomes quieter and more final, never hurried or theatrical."
```

**行为主档案：**

```text
Character acting as HE CHAOZONG. A wiry craftsman in his early fifties whose upper back carries a permanent slight forward curve from decades at the bench, while his feet remain planted flat and balanced. His persistent engine is refusal to let urgency lower the standard: his body grows still when others accelerate. Vocal profile: low dry baritone, measured Mandarin with a light Minnan cadence, short economical phrases; the higher the pressure, the quieter and more final the delivery. Key physical habits and tics: he tests form by hovering his dominant thumb a hair above the surface before making contact; when someone rushes him, his working hand stops while his breathing becomes slower; he conceals concern by examining an object instead of the person speaking. His default face is a narrowed, impersonal work mask that cracks only when fire reveals whether the object survived. Eye life: precise contour-following saccades, long deliberate blinks during decisions, small warm catchlights, gaze reaching the flaw before his head moves. Walking style: a compact "kiln-master tread," short full-foot steps, low center, shoulders level, hands protected near the torso. However, when a finished hand proves true after firing, his jaw releases and one breath escapes before discipline returns.
```

### 阿泉｜`@char_aquan_base`

**平台参数：** 角色图；16:9；2K；保存身份锁定。守火状态使用局部编辑增加汗、灰和疲态。

```text
Three studio photographs of the same real Chinese male pottery apprentice, about eighteen years old in Ming-dynasty Dehua, arranged as one clean film casting sheet on a flat neutral mid-grey backdrop. The largest panel is a head-and-shoulders portrait in three-quarter view: a youthful angular face not yet hardened by age, alert dark eyes with live catchlights, straight black brows, sun-browned untreated skin, black hair tied into a practical cloth-bound knot, no facial hair, an earnest expression held slightly too tightly. A smaller front wardrobe-and-proportion view shows his slim strong body from neck to cloth shoes without a head. A smaller back full-body view shows the same proportions and identical faded indigo cross-collar work jacket, pale inner shirt, dark wrapped trousers, cloth belt and worn shoes. His forearms and fingertips carry light clay residue. Soft even working light from camera-left, neutral color. The same real person, body proportions, hands, hair silhouette and wardrobe remain consistent across all panels.
```

**固定声音档案：**

```text
"An eighteen-year-old Chinese pottery apprentice speaking Mandarin with a light Minnan cadence. Clear youthful tenor, quick breath and respectful delivery; under deadline pressure the words accelerate, then fall quiet when his master decides."
```

**行为主档案：**

```text
Character acting as AQUAN. A slim strong apprentice of eighteen with a slightly high center of gravity, shoulders ready to lift and feet constantly prepared for the next instruction. His persistent engine is the need to prove reliable before he fully understands the master's standard, so speed arrives before judgment. Vocal profile: clear youthful tenor, quick respectful Mandarin with a light Minnan cadence; under deadline pressure his words bunch together, then shorten when authority closes the discussion. Key physical habits and tics: he checks fragile weight twice by shifting it between his palms; when waiting for approval, his fingers tighten under an object while his elbows draw inward; he hides doubt by nodding too early. His default face is eager concentration, and the mask cracks into open alarm whenever time and craftsmanship collide. Eye life: rapid saccades between the master's hands, the object and the doorway, stress blink-bursts, then an unblinking hold when learning something important; catchlights remain clear. Walking style: a careful "apprentice carry," quick short steps, knees soft, torso vertical, hands acting as a stable platform. However, when entrusted with the finished porcelain, his tempo drops and every footfall becomes measured.
```

### 报信窑工｜`@char_kiln_worker_base`

**平台参数：** 角色图；16:9；2K。

```text
Three studio photographs of the same real Ming-dynasty Dehua kiln worker in his late thirties on a neutral mid-grey backdrop. Large three-quarter portrait with a square sun-darkened face, damp hair tied under a worn cloth wrap, clear dark eyes with live catchlights, soot in skin creases and breathless urgency. Headless front wardrobe-and-proportion view and back full-body view show a sturdy laborer's build, rough brown cross-collar jacket, rolled sleeves, wrapped trousers, cloth shoes and soot-marked forearms. Neutral working light, untreated skin, consistent real identity and wardrobe across panels.
```

**固定声音档案：**

```text
"A breathless Ming-dynasty kiln worker in his late thirties, speaking direct Mandarin with a stronger Minnan cadence. Rough mid-baritone projected from a doorway, urgent but intelligible, with audible breath from running."
```

### 明代窑工群体｜`@crowd_ming_kiln_workers`

```text
A photorealistic production casting sheet of twelve to sixteen Ming-dynasty Dehua kiln workers as one coordinated labor group, Chinese men ranging from late teens to late fifties, varied heights and sturdy working builds, individually distinct faces, rough undyed brown, grey and faded indigo cross-collar work clothes, rolled sleeves, cloth headwraps and soot-marked forearms. They carry fragile kiln furniture and porcelain with practiced staggered timing rather than synchronized choreography. Neutral studio background and even working light, clear identity variation, no duplicated faces.
```

### 当代工匠群体｜`@crowd_modern_artisans`

```text
A photorealistic production casting sheet of six contemporary Dehua ceramic artisans, Chinese women and men from their twenties to sixties, varied heights and builds, practical linen shirts, neutral aprons, work trousers and clay-marked hands. Each person performs one distinct craft posture: washing clay, throwing, hand-building, carving, trimming and glazing. Neutral studio background, even working light, realistic faces and hands, no duplicated identities.
```

### 旁白固定声音

```text
"A mature Mandarin documentary narrator, gender-neutral presentation, warm restrained mid-low register, calm breath, clear standard pronunciation and measured historical authority; intimate rather than promotional, with a slight softening on the words ‘中国白’."
```

## 角色状态局部编辑

### 何朝宗守火状态｜`@char_he_chaozong_firelit`

```text
Edit the approved @char_he_chaozong_base asset into his overnight kiln-watching state.

CHANGE:
Add a fine layer of kiln soot along the forehead and sleeve edges, mild fatigue under the eyes, a faint dry sheen of sweat at the temples, and warm fire reflections in the pupils. Keep the skin physically real and the catchlights small.

PRESERVE EXACTLY:
Face identity, facial proportions, natural asymmetry, hair, facial hair, body proportions, wardrobe construction, pose, framing and all permanent marks.

ONLY CHANGE:
Soot, restrained fatigue, slight sweat and fire reflection. Everything else remains identical.
```

### 阿泉守火状态｜`@char_aquan_firelit`

```text
Edit the approved @char_aquan_base asset into his overnight fire-tending state.

CHANGE:
Add sweat-darkened hair at the temples, fine ash on both forearms, a damp collar, reddened tired eyes that remain alive, and warm kiln-fire reflections across the face.

PRESERVE EXACTLY:
Identity, proportions, hair structure, wardrobe, hands, pose, camera, background and all permanent details.

ONLY CHANGE:
Sweat, ash, fatigue and fire reflection. Everything else remains identical.
```

## 场景资产生成提示词与 GEO 地图

### 当代德化白瓷展厅｜`@loc_dehua_gallery_modern`

```text
A photorealistic three-quarter wide view of a contemporary Dehua white-porcelain gallery, seen diagonally from the entrance at adult chest height. A single glass display case stands in the midground slightly frame-right, with one white Guanyin porcelain figure centered inside; a clear visitor lane runs along the front and left side of the case. Dark charcoal stone flooring, warm-grey walls, restrained museum labels, clean glass and subtle reflections. The case spotlight is the only bright source, falling from upper camera-right and casting soft shadows toward frame-left. Quiet empty production plate, stable geometry, natural color, refined museum realism.
```

```text
GEO SPATIAL LAYOUT — MODERN GALLERY
CAMERA SAFE SIDE = visitor aisle in front of and left of the display case
180° AXIS = line between the girl and the porcelain statue through the glass
ENTRY = frame-left background
PRIMARY ANCHOR = glass display case, midground frame-right
SECONDARY ANCHOR = narrow wall panel, background frame-left
ACTION ZONE = 0.5 meter visitor strip directly in front of the case
BACKGROUND BOUNDARY = warm-grey exhibition wall
PRIMARY LIGHT = display spotlight from upper camera-right
SHADOW DIRECTION = soft falloff toward frame-left and rear
```

### 明代何朝宗作坊｜`@loc_he_workshop_ming_day`

```text
A photorealistic three-quarter wide view of a late-Ming Dehua porcelain workshop, camera at seated chest height from the south corner looking diagonally across the room. A heavy wooden workbench occupies the center, a tall latticed window sits frame-right, the main doorway is frame-left background, tool racks and covered clay jars line the rear plaster wall. Packed-earth floor, lime-plaster walls, dark timber beams, damp clay, bamboo tools and linen cloth show real use. Cool morning daylight enters only from the frame-right window, producing long soft shadows toward frame-left. Empty production plate with clear walking lanes around the bench and stable practical geography.
```

```text
GEO SPATIAL LAYOUT — MING WORKSHOP
CAMERA SAFE SIDE = south side of the central workbench
180° AXIS = doorway to window across the workbench
ENTRY = frame-left background doorway
PRIMARY ANCHOR = central wooden workbench
SECONDARY ANCHOR = tall latticed window, frame-right
ACTION ZONE = one-meter ring around the workbench
BACKGROUND BOUNDARY = rear plaster wall with tool rack and clay jars
PRIMARY LIGHT = cool daylight from frame-right window
SHADOW DIRECTION = toward frame-left and slightly forward
```

### 德化龙窑旺火｜`@loc_dragon_kiln_fire`

```text
A photorealistic three-quarter wide view along a Ming-dynasty Dehua hillside dragon kiln at night, camera low on the safe working side of the firing chamber. The long brick kiln climbs diagonally into the dark hillside; the active fire mouth sits frame-left foreground, loading chamber and sealed kiln door occupy midground, and the kiln back rises frame-right background. Charred brick, packed earth, ash, firewood stacks and heat-darkened tools show heavy use. Kiln fire is the only strong warm source, throwing orange rim light and moving reflections while faces remain mostly on the shadow side. Dense physical heat, sparks and smoke follow the uphill draft.
```

```text
GEO SPATIAL LAYOUT — DRAGON KILN
CAMERA SAFE SIDE = packed-earth working lane beside the kiln wall
180° AXIS = uphill line of the dragon kiln
ENTRY = downhill frame-left background
PRIMARY ANCHOR = active fire mouth, frame-left foreground
SECONDARY ANCHOR = sealed kiln door, midground center
ACTION ZONE = working lane between firewood stack and kiln wall
BACKGROUND BOUNDARY = kiln back climbing into the hillside
PRIMARY LIGHT = fire from frame-left foreground
SHADOW DIRECTION = uphill and camera-right
```

### 德化龙窑黎明开窑｜`@loc_dragon_kiln_dawn_open`

```text
The same Ming-dynasty Dehua dragon kiln geography at first dawn after firing. Three-quarter view from the safe working lane toward the kiln mouth. The opened brick door sits midground center, the fire mouth remains frame-left foreground, and the uphill kiln body recedes frame-right. Dense hot vapor and fine ash pour outward before thinning. Cool blue-grey dawn enters from the open hillside behind camera-right, while residual amber heat glows inside the chamber. Wet-looking heat shimmer, charred brick, packed earth and exhausted stillness; stable continuity with the night firing location.
```

### 德化山路、江流与泉州港｜`@loc_dehua_mountain_route_ming`、`@loc_river_quanzhou_trade_route`

```text
A photorealistic late-Ming Dehua mountain trade route at pale morning: narrow stone-and-earth path descending through humid green hills, two porters carrying one wrapped wooden porcelain crate on a shoulder pole, layered ridgelines fading into mist, natural gravity and uneven foot placement. Matching continuation plate: a narrow bamboo raft on a broad river carrying the same crate toward a busy but grounded Quanzhou maritime port, timber docks and Chinese sailing ships ahead, soft overcast light and stable left-to-right travel direction.
```

### 海外流转蒙太奇场景包

```text
Southeast Asia trade plate: a humid early-modern port interior with dark tropical wood, woven mats and warm diffused daylight, composed around two hands lifting a small white porcelain tea bowl.

Persian trade plate: an early-modern Persian merchant interior with honey-colored plaster, restrained geometric textiles and side light, composed around two hands slowly turning a white porcelain vase to examine its glaze.

European collection plate: a seventeenth-century European cabinet room with dark oak shelving and deep burgundy velvet, composed around two pale hands placing the same white porcelain Guanyin figure onto a velvet pad.

Overseas museum plate: a modern international museum display with clean glass, charcoal walls and one precise spotlight on the same white porcelain figure, leaving negative space for documentary montage editing.
```

### 当代德化瓷艺工坊｜`@loc_dehua_workshop_modern`

```text
A photorealistic three-quarter wide view of a contemporary Dehua ceramic workshop, camera at waist height from the entrance looking diagonally across a long shared worktable. Clay-washing basin and wedging surface sit frame-left, pottery wheel and hand-building station occupy center, carving and trimming benches run frame-right, glazing area recedes to the rear, and a working kiln glows through an open safety door in the background. Whitewashed walls, timber shelves, stainless sinks, linen aprons, wet clay and porcelain tools. Soft north-window daylight from frame-left is the primary source, with restrained kiln warmth only in the deep background.
```

```text
GEO SPATIAL LAYOUT — MODERN WORKSHOP
CAMERA SAFE SIDE = visitor lane along the front of the shared worktable
180° AXIS = long direction of the worktable
ENTRY = foreground frame-left
PRIMARY ANCHOR = shared worktable, center
SECONDARY ANCHOR = glowing kiln doorway, background center-right
ACTION ZONE = stations along both sides of the worktable
BACKGROUND BOUNDARY = tool shelves and kiln wall
PRIMARY LIGHT = soft north-window daylight from frame-left
SHADOW DIRECTION = toward frame-right
```

### 德化群山与古窑址｜`@loc_dehua_mountains_misty`、`@loc_ancient_kiln_ruins`

```text
A photorealistic dawn aerial over the layered mountains of Dehua, low white mist flowing through valleys, restrained green and slate tones, one contemporary ceramic workshop chimney releasing a thin column of white smoke. Matching ground-level insert of ancient dragon-kiln brick ruins on a damp hillside, broken walls emerging briefly through mist, no people, soft overcast light, historically grounded and free of fantasy atmosphere.
```

## 关键道具生成提示词

### 德化白瓷观音像总资产｜`@prop_guanyin_finished`

```text
Photorealistic museum-grade product photograph of one late-Ming Dehua white-porcelain Guanyin figure on a neutral charcoal matte surface. The figure stands in restrained flowing robes, head gently lowered, face calm and human, one hand held near the chest with five elegant naturally separated fingers and the other hand relaxed; finely incised hair and robe folds, balanced classical proportions, no ornate colored decoration. Warm ivory-white glaze with a faint creamy undertone, subtle pooling in recesses, smooth but not plastic, translucent thin sections that glow only when light passes through them. A small recessed maker's mark area on the back. Soft directional working light reveals contour and glaze; exact same sculpture identity for all historical and modern appearances.
```

### 瓷像状态变体

**未烧、手势不正确｜`@prop_guanyin_clay_tight_hand`**

```text
Edit the approved Guanyin sculpture into an unfired damp porcelain-clay state. Replace the warm glazed surface with fine matte wet white clay while preserving the exact sculpture proportions and robe design. The hand near the chest is slightly clenched; three fingers crowd together with insufficient separation. Preserve face, body, garment folds, pose, camera and lighting direction exactly.
```

**未烧、修复完成｜`@prop_guanyin_clay_open_hand`**

```text
Edit @prop_guanyin_clay_tight_hand only at the near-chest hand. Rebuild the three crowded fingers as five anatomically elegant, naturally separated damp-clay fingers, palm gently open outward. Preserve the entire sculpture identity, face, robe, moisture, camera, background and light exactly. Only the hand changes.
```

**刚出窑｜`@prop_guanyin_fired_hot`**

```text
Edit the approved finished Guanyin asset into its just-fired state inside an opened saggar. Preserve the exact sculpture, hand gesture and glaze identity. Add residual physical heat shimmer, a few fine ash particles at the base and warm internal reflections from the kiln; the porcelain itself remains warm ivory-white and does not emit supernatural light.
```

### 明代瓷塑工具组｜`@prop_ming_tools`

```text
Photorealistic top-down product sheet of authentic hand-used porcelain sculpting tools on a neutral grey stone surface: one slender bamboo carving knife with a sharpened flat tip, one small bamboo scraper, one broader curved scraper, one folded damp linen cloth and one dark bamboo tool cylinder. Natural bamboo grain, clay residue, worn edges and plain unbranded surfaces. Each tool is separate, fully visible and correctly scaled to an adult hand.
```

### 匣钵、印章和运输箱

```text
Photorealistic product sheet containing three separate late-Ming Dehua production objects on a neutral surface: a two-piece refractory clay saggar large enough to enclose the Guanyin figure, rough heat-marked ceramic walls and fitted lid; a small square artisan seal with a recessed Chinese maker-mark matrix; and a sturdy unpainted wooden shipping crate lined with coarse undyed cloth and tied with natural fiber rope. Real materials, period construction, no modern hardware, no decorative branding.
```

### 海外贸易瓷器组｜`@prop_trade_porcelain_set`

```text
Photorealistic product sheet of three related Dehua white-porcelain exports on a neutral charcoal surface: a small thin tea bowl, a slender bottle vase and the same Guanyin figure. Warm ivory-white glaze, restrained classical forms, subtle translucency at thin rims, no painted color, no modern logos. Consistent material and glaze identity across all three objects.
```

### 细白瓷泥｜`@prop_white_clay_lump`

```text
Photorealistic close product photograph of a palm-sized piece of finely prepared Dehua white porcelain clay on a neutral grey ceramic surface. Moist, dense and smooth like soft paste, naturally irregular hand-torn edges, faint finger pressure marks, cool soft working light, no tools and no text.
```

## 文字资产

| 资产 | 精确文字 | 建议处理 |
|---|---|---|
| `@text_he_chaozong_mark` | 何朝宗 | 制作透明底阴刻/印章字形，分别用于瓷像背部特写和落款镜头 |
| `@text_blanc_de_chine` | Blanc de Chine | 制作温暖象牙白手写英文透明层，视频组7后段叠加 |
| `@text_final_titles` | 千年窑火　一脉传承 / 世界陶瓷之都　德化 | 后期两段依次淡入，避免模型生成错字 |

## 资产压力测试

### 角色

- 小女孩、年轻瓷艺师、何朝宗、阿泉各做至少10次测试。
- 覆盖正面、3/4、侧面；近、中、远景；中性光、作坊窗光和窑火光。
- 何朝宗与阿泉必须测试双人同框、与瓷坯同框、手持工具和守火状态。
- 通过条件：10/10身份可辨，无换脸、无融合、无状态污染，眼神光自然，手部适合工艺特写。

### 瓷像

- 同一造像必须测试成瓷、未烧手势错误、未烧修复、刚出窑、当代展柜五种状态。
- 脸、衣纹、身体比例和整体轮廓始终一致；只允许材质、手势和温度状态发生定义内变化。
- 手部近景必须连续测试，确保五指数量、关节方向和掌心朝向正确。

### 场景

- 作坊、龙窑和当代工坊分别测试主视角、反打和近距离工作机位。
- 锚点、入口、窗户、工作台、窑口、光线方向和180°轴线必须保持成立。
- 若测试失败，先修改资产或GEO定义；单个镜头连续失败10–15次后拆镜头或减少动作。

## Seedance 2.5 视频提示词

> 使用前：把建议标签映射为平台真实 `@tag`。文字资产在后期叠加。每组时间码从零开始，组间依靠尾帧动作、声音和光线连续性衔接。

### 视频组1｜00:00–00:16｜16s

**平台参数：** Seedance 2.5；参考生视频；16秒；9:16；开启同步音频。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_dehua_gallery_modern` | 图片 | 展厅空间、展柜、材质、灯光方向 | 原图构图、人物 | 2–16s |
| `@prop_guanyin_finished` | 图片 | 瓷像身份、釉色、手势、衣纹 | 产品照背景与机位 | 2–16s |
| `@char_girl_modern_base` | 图片 | 女孩身份、比例、服装 | 角色图背景与灯光 | 8–13s |
| `@char_ceramist_modern_base` | 图片 | 瓷艺师身份、手形、服装 | 角色图背景与构图 | 12–15s |

```text
SCENE CONTEXT
A contemporary Dehua porcelain gallery emerges from black. A girl studies a white Guanyin figure and asks why pure white can be so beautiful; the young ceramic artist answers only with a silent gesture. The maker's mark bridges the film into the Ming dynasty.

ACTIVE REFERENCES
Use @loc_dehua_gallery_modern only for gallery geography, display-case materials and spotlight direction. Use @prop_guanyin_finished only for the exact sculpture, warm-white glaze, open hand and robe folds. Use @char_girl_modern_base for the girl's identity and wardrobe. Use @char_ceramist_modern_base for the artist's identity, hands and wardrobe. Do not inherit reference compositions or studio backgrounds.

GEO SPATIAL LAYOUT
The display case is midground frame-right; the visitor lane is in front of it; entry is frame-left background. The girl stands within 30 centimeters of the glass, centered slightly left of the statue. The artist stands half a step behind and frame-left of the girl. Spotlight comes from upper camera-right.

FORMAT MODE
Controlled multi-shot sequence with motivated hard cuts and one sound-led smash transition. The opening black frame is explicitly required by the script.

ACTION TIMING
0:00–0:02 — Full black. Only a low kiln-fire murmur approaches from far away, gaining body and proximity.
0:02–0:05 — A single display light clicks on and reveals the complete white Guanyin figure inside glass. Camera holds still long enough to establish the display case and warm-white glaze.
0:05–0:08 — Three precise close details through hard cuts: robe-fold curve, fingertip arc, soft shadow beneath the lowered eyelids. The glaze remains physical ivory-white, never self-luminous.
0:08–0:12 — Medium profile of the girl already on tiptoe, palms away from the glass, eyes making small contour-following saccades. She asks, “它只有白色，为什么这么好看？” Her voice is a clear soft child treble; ambience ducks under the exact line.
0:12–0:15 — The artist does not speak. Before the girl's sentence fully ends, her eyes soften; she places one open palm lightly on the glass, aligned with the porcelain hand on the other side. Camera trucks behind the statue without crossing the girl-statue axis and settles on the recessed maker-mark area.
0:15–0:16 — Hold the maker-mark surface clean for the separate “何朝宗” overlay. One sharp bamboo-knife scrape cuts through the silence; the porcelain texture fractures into damp clay as a smash transition to the Ming workshop.

PHYSICS
Glass reflections stay subtle and consistent. The girl's rise onto her toes includes heel lift, ankle balance and body settling. The artist's palm makes gentle flat contact without sliding. Camera movement has human mass and no floating drift.

LIGHTING
The display spotlight is the only bright source, upper camera-right, with soft falloff toward frame-left. Keep skin natural and subdued; preserve clear small catchlights in the girl's eyes.

AUDIO
No music. Kiln-fire murmur, display-light click, quiet gallery air, exact girl dialogue, slight cloth movement, palm touching glass and one clean bamboo-knife scrape. No other speech.

POSITIVE CONSTRAINTS
Exactly one girl, one young ceramic artist and one Guanyin figure. No visitors, no duplicate statue, no extra text. Preserve negative space for the maker-mark overlay.
```

### 视频组2｜00:16–00:42｜26s

**平台参数：** Seedance 2.5；参考生视频；26秒；9:16；开启同步音频。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_he_workshop_ming_day` | 图片 | 作坊空间、工作台、门窗、窗光 | 原图构图 | 全程 |
| `@char_he_chaozong_base` | 图片 | 何朝宗身份、手、服装 | 角色图背景 | 全程 |
| `@char_aquan_base` | 图片 | 阿泉身份、服装、体型 | 角色图背景 | 全程 |
| `@char_kiln_worker_base` | 图片 | 窑工身份与服装 | 角色图背景 | 3–10s |
| `@prop_guanyin_clay_tight_hand` | 图片 | 瓷坯身份、湿泥材质、错误手势 | 产品照机位 | 全程 |
| `@prop_ming_tools` | 图片 | 竹刀和工具形制 | 产品照构图 | 18–26s |

```text
SCENE CONTEXT
Inside He Chaozong's Ming-dynasty workshop, the kiln deadline collides with his refusal to fire a flawed Guanyin hand.

ACTIVE REFERENCES
Use @loc_he_workshop_ming_day only for room geography, materials, anchors and frame-right window light. Use each character reference only for identity, body, hands and wardrobe. Use @prop_guanyin_clay_tight_hand for the exact damp sculpture and crowded three-finger hand. Use @prop_ming_tools only for the bamboo knife. Do not inherit studio backgrounds or reference framing.

GEO SPATIAL LAYOUT
Workbench center; doorway frame-left background; window frame-right; tool rack rear wall. He Chaozong stands on the south side of the bench, Aquan on the north side, kiln worker remains at the doorway. The camera stays on the south safe side of the doorway-window axis.

FIRST FRAME AND SPATIAL BLOCKING
The first visible frame already contains He Chaozong, Aquan and the full damp Guanyin blank around the workbench. The kiln worker is a scripted later entrant at the frame-left doorway. Exact total after entrance: three men and one sculpture.

FORMAT MODE
Controlled multi-shot sequence with hard cuts. Preserve left-right positions, window-light direction and sculpture hand state across cuts.

ACTION TIMING
0:00–0:03 — Wide three-quarter workshop view. The damp Guanyin blank stands upright on the workbench; He Chaozong inspects it without touching while Aquan waits opposite him. The previous knife scrape resolves into real workshop sound.
0:03–0:10 — Running footsteps stop at the doorway. The breathless kiln worker braces one hand on the frame and says exactly, “何师傅，龙窑就要封火了！错过这一窑，泉州港的船可不等人。” The kiln worker projects through running breath; He Chaozong's eyes reach the doorway before his head turns, then return to the sculpture before the line ends.
0:10–0:14 — Aquan places both palms under the sculpture base, tests its weight twice and carefully lifts it. Aquan takes two quick stable steps toward the doorway; the sculpture remains vertical.
0:14–0:18 — He Chaozong's right hand enters frame and stops Aquan within half a meter of the bench. He Chaozong does not look at Aquan. He leans toward the sculpture; his gaze follows the contour and lands on the slightly clenched hand.
0:18–0:21 — Tight hand-and-eye insert. He Chaozong's working hand hovers a hair above the wrong fingers. Aquan's grip tightens under the base and he asks, “师父，来不及了——” His words accelerate and stop unfinished.
0:21–0:26 — He Chaozong picks up the bamboo knife. Without theatrical wind-up, the blade is already mid-cut; three crowded clay finger forms shear away and fall to the wood with real damp weight. He says quietly and exactly, “手不对，烧出来也是废的。” Hold on the fallen clay and Aquan's arrested breath.

PHYSICS
The unfired sculpture has fragile mass. Aquan's elbows draw inward under the weight; steps transfer weight heel to toe. He Chaozong makes clean supported cuts; damp clay compresses before separating, then falls and deforms slightly on contact with the bench. No flying dry fragments.

LIGHTING
Cool daylight from the frame-right window remains the only primary source. Faces turn through light and shadow naturally; no opposing front key.

AUDIO
No music. Workshop room tone, distant kiln activity, running footsteps, breath, cloth, damp clay, wood and bamboo knife. Speak only the three exact quoted lines. Silent characters do not move their lips.

CHARACTER ACTING
He Chaozong's objective is to prevent a flawed piece from entering the kiln; deadline pressure makes him slower and quieter. Aquan's objective is to deliver the piece on time; his tactic shifts from careful obedience to verbal pleading, visible in tightened fingers and faster breath. The kiln worker's urgency remains physical from the run.

POSITIVE CONSTRAINTS
Exactly He Chaozong, Aquan, one kiln worker and one sculpture. The wrong hand is the only sculpture flaw shown. The bamboo knife remains in He Chaozong's right hand after pickup.
```

### 视频组3｜00:42–01:00｜18s

**平台参数：** Seedance 2.5；参考生视频；18秒；9:16；开启同步音频。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_he_workshop_ming_day` | 图片 | 作坊空间与窗光 | 原图机位 | 全程 |
| `@char_he_chaozong_base` | 图片 | 身份、双手与服装 | 背景 | 全程 |
| `@char_aquan_base` | 图片 | 身份与服装 | 背景 | 13–18s |
| `@prop_guanyin_clay_tight_hand` | 图片 | 原瓷坯身份与湿泥 | 错误手势只用于开头 | 0–3s |
| `@prop_ming_tools` | 图片 | 竹刀、刮刀、湿布 | 产品照机位 | 全程 |

```text
SCENE CONTEXT
He Chaozong rebuilds the Guanyin hand from wet porcelain clay while Aquan watches the speed and precision of the craft.

ACTIVE REFERENCES
Preserve He Chaozong's identity and hands from @char_he_chaozong_base, Aquan from @char_aquan_base, workshop geography from @loc_he_workshop_ming_day, and tool shapes from @prop_ming_tools. The sculpture face, robe and proportions remain identical to @prop_guanyin_clay_tight_hand while only the removed hand is rebuilt.

GEO SPATIAL LAYOUT
Workbench center, window frame-right, doorway frame-left background. He Chaozong remains on the south side; Aquan stands north side, one step back. Camera stays on the south side of the axis.

FORMAT MODE
Controlled craft montage with explicit hard cuts, all within the same workbench geography and light direction.

ACTION TIMING
0:00–0:03 — Start with the bamboo knife already scraping the cut wrist surface flat. He Chaozong's left hand supports the arm; his right hand makes short controlled cuts. Damp clay curls gather on the bench.
0:03–0:06 — Tight insert: porcelain clay is washed and pressed between fingers until smooth like dense paste. Water clings and moves under gravity.
0:06–0:09 — He Chaozong supports a small clay mass in his palm; one thumb presses from beneath and a knuckle ridge rises gradually. The hand shape remains anatomical and delicate.
0:09–0:12 — Bamboo knife cuts finger separations; curved scraper thins the sleeve edge; slip joins the rebuilt hand to the arm. Each tool performs one clear action in its own hard-cut shot.
0:12–0:14 — Damp linen wipes away loose clay. He Chaozong stops the cloth exactly when the contour becomes clean.
0:14–0:18 — Aquan watches He Chaozong's hands, eyes moving from tool to wet fingers. Before He Chaozong looks up, Aquan asks exactly, “师父，这次……可以了吧？” His grip on the table edge eases after the question but his breath remains held.

PHYSICS
Wet clay deforms under pressure, holds tool marks, joins through viscous slip and leaves residue on bamboo and cloth. Fingers emerge through additive shaping and clean separation, never morph instantly. Hands stay anatomically correct.

LIGHTING
Stable cool daylight from frame-right window, soft shadow toward frame-left. Moist clay catches narrow highlights without becoming glossy plastic.

AUDIO
No music. Increasing rhythm of bamboo scraping, wet clay press, scraper pass, cloth wipe, Aquan's exact line and held breath. No other speech.

CHARACTER ACTING
He Chaozong pursues correctness through complete concentration; his tempo is fast in the fingers but still in the torso and face. Aquan wants approval and permission to resume the deadline; he watches before speaking, nods almost too early, then restrains it.

POSITIVE CONSTRAINTS
Exactly He Chaozong, Aquan and one sculpture. No kiln worker. No extra hands. One pair of He Chaozong's hands performs every craft action; the sculpture body and face never change.
```

### 视频组4｜01:00–01:18｜18s

**平台参数：** Seedance 2.5；参考生视频；18秒；9:16；开启同步音频。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_he_workshop_ming_day` | 图片 | 工作台、窗户、窗光方向 | 原图构图 | 全程 |
| `@char_he_chaozong_base` | 图片 | 身份、手、服装、表演核心 | 背景 | 全程 |
| `@char_aquan_base` | 图片 | 身份和服装 | 背景 | 14–18s |
| `@prop_guanyin_clay_open_hand` | 图片 | 修复后瓷坯、舒展五指 | 产品照机位 | 全程 |
| `@prop_ming_tools` | 图片 | 竹刀和木筒 | 产品照构图 | 7–18s |

```text
SCENE CONTEXT
He Chaozong turns the repaired wet Guanyin blank into window light, explains that fire must finish what his hands began, opens two fingers by a final fraction and sends the piece to the kiln.

ACTIVE REFERENCES
Use @prop_guanyin_clay_open_hand for the exact repaired sculpture and five-finger geometry. Use @loc_he_workshop_ming_day for window position and light direction. Use character references only for identity, hands and wardrobe.

GEO SPATIAL LAYOUT
Workbench center; window frame-right; He Chaozong south side; Aquan north side. The sculpture rotates on the bench toward the window without changing its position more than 30 centimeters.

FORMAT MODE
Single continuous take with one brief detail emphasis achieved by a gentle push, no cuts.

ACTION TIMING
0:00–0:05 — He Chaozong grips the wooden support beneath the sculpture with both hands and slowly turns it toward the frame-right window. The wet thin porcelain body enters backlight; the face and robe edges become softly translucent.
0:05–0:10 — Camera pushes to a medium close profile of He Chaozong and the sculpture. He keeps his gaze on the hand and says exactly, “我的手只给了她形。最后一关，要交给火。” His low baritone grows quieter at “火”; Aquan listens without speaking.
0:10–0:14 — He Chaozong uses the bamboo knife tip to separate two fingers by a few millimeters. The damp hand changes from restrained to gently open, palm facing outward. His working hand stops; his eyes assess the silhouette before his head moves.
0:14–0:16 — Hold the completed gesture: lowered Guanyin eyes, open palm in window backlight. Aquan's shoulders lower as he understands.
0:16–0:18 — He Chaozong places the bamboo knife into the tool cylinder with one clean contact and says exactly, “送窑。” Aquan steps forward and places both palms under the sculpture base for the next group.

PHYSICS
The sculpture rotates with fragile mass and bench friction. Wet clay bends only where touched by the tool. The knife enters the cylinder under gravity and stops against bamboo. Aquan's hands take weight from below.

LIGHTING
Only cool daylight from the frame-right window. Translucency appears at thin wet edges because light passes through material; no supernatural glow. Maintain live catchlights.

AUDIO
No music. Wooden support turning on bench, cloth and clay contact, two exact lines from He Chaozong, a small bamboo-on-bamboo click, quiet workshop air. Aquan remains silent.

CHARACTER ACTING
He Chaozong's objective shifts from correcting form to committing the piece to fire. His stillness contains the risk; the completed hand releases one small breath. Aquan's urgency converts into careful readiness rather than disappearing.

POSITIVE CONSTRAINTS
Exactly He Chaozong, Aquan and one repaired sculpture. Five visible anatomically correct fingers. No kiln worker, no extra dialogue and no text.
```

### 视频组5｜01:18–01:47｜29s

**平台参数：** Seedance 2.5；参考生视频；29秒；9:16；开启同步音频。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_dragon_kiln_fire` | 图片 | 龙窑结构、窑口、火光、工作通道 | 原图构图 | 全程 |
| `@char_he_chaozong_firelit` | 图片 | 何朝宗身份、守火状态 | 角色图背景 | 17–29s |
| `@char_aquan_firelit` | 图片 | 阿泉身份、汗灰状态 | 角色图背景 | 全程 |
| `@crowd_ming_kiln_workers` | 图片 | 窑工群体人数变化与服装 | 排列构图 | 0–7s |
| `@prop_guanyin_clay_open_hand` | 图片 | 入窑前瓷坯身份 | 产品照机位 | 0–8s |
| `@prop_saggar` | 图片 | 匣钵结构和尺寸 | 产品照构图 | 4–10s |
| `@prop_firewood` | 图片 | 木柴材质与尺度 | 产品照背景 | 17–29s |

```text
SCENE CONTEXT
The repaired Guanyin enters the dragon kiln. Workers seal the chamber; fire transforms clay and glaze while Aquan feeds the kiln and He Chaozong reads the flame until dawn approaches.

ACTIVE REFERENCES
Use @loc_dragon_kiln_fire for kiln geography, fire mouth, sealed door, working lane and single-source fire light. Use @crowd_ming_kiln_workers for twelve to sixteen distinct workers without duplicated faces. Use @prop_guanyin_clay_open_hand and @prop_saggar for the exact sculpture and kiln container. Use firelit character states for He Chaozong and Aquan.

GEO SPATIAL LAYOUT
Fire mouth frame-left foreground; sealed kiln door center midground; kiln climbs frame-right background; workers move through the safe lane. Aquan remains beside the firewood stack within one meter of the fire mouth. He Chaozong stands uphill at the kiln back, looking down the kiln line.

FORMAT MODE
Controlled multi-shot sequence with hard cuts and exact continuity. No random montage shots.

ACTION TIMING
0:00–0:04 — Twelve to sixteen workers pass the supported sculpture and kiln furniture along the chamber in a staggered human chain. Every transfer shows two sets of hands sharing weight before release.
0:04–0:08 — Aquan and one older worker lower the sculpture vertically into the saggar. The base settles; the lid closes with rough ceramic contact.
0:08–0:11 — The kiln door is bricked and sealed. Hands press wet clay into joints; the final brick seats under real resistance.
0:11–0:16 — Inside-kiln material sequence: fire runs along brick walls; wood cracks; heat shimmer distorts air. The saggar remains physically stationary.
0:16–0:20 — Three macro material inserts: damp clay body contracts subtly, glaze particles melt into a continuous skin, porcelain and glaze bond. Show physical transformation, not magical morphing.
0:20–0:24 — Outside, Aquan drives one piece of firewood into the frame-left fire mouth. His shoulder and wrist carry the weight; sweat and ash remain continuous. He immediately reaches for the next piece.
0:24–0:27 — Uphill medium shot of He Chaozong on the shadow side. His eyes compare flame color with the paling horizon; moving orange catchlight lives in his pupils. A deep muffled kiln report sounds. Aquan's hand stops mid-reach before the sound finishes.
0:27–0:29 — He Chaozong sends the final log into the fire with both hands and says quietly and exactly, “守住火。” Hold on Aquan receiving the order with one restrained nod.

PHYSICS
Fragile loads always transfer through shared hand contact. Saggar and bricks have real weight and friction. Fire and sparks follow the uphill draft; smoke moves consistently. Wood accelerates into the fire then stops against fuel. Heat shimmer affects the background, not character anatomy.

LIGHTING
Kiln fire from frame-left foreground is the only strong warm source. Camera stays on the shadow side; faces retain deep shadow with orange rim, sweat speculars and eye glints. The horizon gradually cools toward blue-grey dawn.

AUDIO
No music. Worker steps, shared exertion breaths, rough saggar lid, brick, wet seal clay, wood crack, kiln roar, deep kiln report and He Chaozong's exact line. No extra shouted instructions.

CHARACTER ACTING
Aquan's objective is to keep the heat stable; fatigue moves into repetitive shoulder-led work and stops instantly at the kiln sound. He Chaozong's objective is to read and control the firing; he moves least, scans flame and horizon, and becomes quieter when risk peaks.

POSITIVE CONSTRAINTS
Exactly one Guanyin inside one saggar. Twelve to sixteen workers only in the loading beat; later exterior shots contain He Chaozong and Aquan. Fire direction, soot, sweat, sculpture state and kiln geography remain continuous.
```

### 视频组6｜01:47–02:11｜24s

**平台参数：** Seedance 2.5；参考生视频；24秒；9:16；开启同步音频。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_dragon_kiln_dawn_open` | 图片 | 开窑空间、冷热光、热气 | 原图构图 | 0–16s |
| `@loc_dehua_mountain_route_ming` | 图片 | 山路、雾、行进方向 | 画面人物 | 19–22s |
| `@loc_river_quanzhou_trade_route` | 图片 | 竹筏、江流、港口方向 | 画面人物 | 22–24s |
| `@char_he_chaozong_firelit` | 图片 | 何朝宗身份和疲态 | 背景 | 5–19s |
| `@char_aquan_firelit` | 图片 | 阿泉身份和疲态 | 背景 | 5–10s |
| `@prop_guanyin_fired_hot` | 图片 | 刚出窑瓷像、釉色、五指 | 产品照机位 | 3–19s |
| `@prop_saggar` | 图片 | 匣钵 | 产品照背景 | 0–8s |
| `@prop_he_stamp` | 图片 | 印章形制 | 产品照构图 | 14–17s |
| `@prop_shipping_crate` | 图片 | 包布和木箱 | 产品照构图 | 17–24s |

```text
SCENE CONTEXT
At dawn the kiln opens. He Chaozong ignores the whole statue until he verifies the repaired hand, stamps the porcelain, packs it, and sends it down the mountain toward the river and port.

ACTIVE REFERENCES
Use @loc_dragon_kiln_dawn_open for identical kiln geography and dawn light. Use @prop_guanyin_fired_hot for the exact fired sculpture and open five-finger hand. Use @prop_he_stamp and @prop_shipping_crate only for object identity and scale. Use route references only after the hard cut from the kiln.

GEO SPATIAL LAYOUT
Opened kiln door center; fire mouth frame-left; safe lane foreground. He Chaozong stands center foreground facing the open chamber; Aquan stands frame-left of him. Travel after packing always moves screen-left to screen-right.

FORMAT MODE
Controlled multi-shot sequence with hard cuts and one heat-vapor reveal.

ACTION TIMING
0:00–0:03 — The kiln door opens. Dense hot vapor surges toward camera and fully obscures the chamber, then thins under cool dawn air.
0:03–0:07 — The Guanyin appears inside the opened saggar: warm ivory-white glaze, faint creamy warmth and translucent thin edges. Camera does not move until the full silhouette reads.
0:07–0:10 — Aquan starts to reach with his right hand, but heat pushes him back; fingers recoil, wrist flexes and his weight shifts to the rear foot. He does not touch the porcelain.
0:10–0:14 — He Chaozong wraps coarse cloth around both hands and lifts the statue from below. He does not inspect the face or full figure; his eyes go directly to the repaired hand. Close focus shows five complete open fingers.
0:14–0:17 — His jaw releases and one breath escapes. He turns the sculpture enough to expose the recessed back area, presses the square stamp once and removes it vertically. Hold the clean mark area for the separate “何朝宗” overlay.
0:17–0:19 — The sculpture is wrapped in undyed cloth and lowered into one fitted wooden crate. The lid closes and rope tightens.
0:19–0:22 — Hard cut to two porters descending the misty Dehua mountain path with the same crate on a shoulder pole, left-to-right. Their knees absorb the uneven ground.
0:22–0:24 — Match cut from the moving crate to the same crate on a bamboo raft gliding left-to-right into a wider river toward distant port masts.

PHYSICS
Hot vapor expands then dissipates. Heat causes Aquan's real reflex and rearward weight transfer. He Chaozong lifts through cloth with the statue's mass visible in shoulders and elbows. Stamp pressure is straight and controlled. Porters share load; raft displacement and water wake are natural.

LIGHTING
Cool dawn from camera-right mixes with residual amber heat inside the kiln. Preserve warm ivory glaze without clipping to pure white. Mountain and river shots use soft overcast morning continuity.

AUDIO
No music and no dialogue. Brick scrape, vapor rush, low kiln tick, Aquan's involuntary breath, coarse cloth, stamp contact, rope tension, porter footfalls, river water and bamboo creak.

CHARACTER ACTING
He Chaozong's only objective is to learn whether the hand survived. His gaze excludes everything else; relief appears as one released jaw and breath, then returns immediately to work. Aquan's impulse to touch is checked by heat and becomes attentive observation.

POSITIVE CONSTRAINTS
Exactly one statue, one saggar, one stamp and one crate. The five repaired fingers are complete. Preserve clean negative space for the maker-mark overlay; no other text.
```

### 视频组7｜02:11–02:30｜19s

**平台参数：** Seedance 2.5；参考生视频；19秒；9:16；开启同步音频；历史蒙太奇。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_river_quanzhou_trade_route` | 图片 | 江流、港口、商船、运动方向 | 人物身份 | 0–6s |
| `@loc_southeast_asia_trade` | 图片 | 南洋材质与手部空间 | 人物脸部 | 6–9s |
| `@loc_persian_trade` | 图片 | 波斯空间与光线 | 人物脸部 | 9–11s |
| `@loc_european_collection` | 图片 | 欧洲收藏室、天鹅绒 | 人物脸部 | 11–14s |
| `@loc_overseas_museum` | 图片 | 现代博物馆陈列 | 原图构图 | 14–17s |
| `@prop_shipping_crate` | 图片 | 同一运输箱 | 产品照背景 | 0–6s |
| `@prop_trade_porcelain_set` | 图片 | 茶盏、瓷瓶、瓷像材质身份 | 产品照机位 | 6–17s |
| `@prop_navigation_map` | 图片 | 航海图纸张与航路 | 产品照构图 | 13–16s |

```text
SCENE CONTEXT
Dehua porcelain moves from river to sea and across cultures. The same warm white passes through Southeast Asian, Persian, European and museum light while narration names its journey and its later European name.

ACTIVE REFERENCES
Use each location reference only for its period geography, materials and light. Use @prop_trade_porcelain_set for consistent warm-ivory Dehua material across bowl, vase and Guanyin. Use @prop_shipping_crate for the same export crate. Do not inherit faces from any trade reference; hands are anonymous and culturally distinct without caricature.

FORMAT MODE
Controlled historical montage with match cuts following one continuous white visual line. Hard cuts only; each shot has one readable object action.

ACTION TIMING
0:00–0:03 — The bamboo raft travels left-to-right. Its river wake widens until the bright water line fills frame.
0:03–0:06 — Match cut from river line to the horizon at sea. A late-Ming Chinese merchant ship raises sail and exits port left-to-right, carrying the crate below deck.
0:06–0:09 — Southeast Asian hands lift the thin white tea bowl. The rim crosses the same screen line and catches warm humid daylight.
0:09–0:11 — Persian hands rotate the white porcelain vase once; glaze reflections travel across its curved surface.
0:11–0:14 — European hands set the same Guanyin figure on deep burgundy velvet. The base compresses the fabric slightly.
0:14–0:17 — Three fast but readable match cuts: white porcelain in a Dutch-style still-life painting detail, beside an inked maritime route on an old map, then behind glass under a modern museum spotlight.
0:17–0:19 — Hold the warm white porcelain against quiet dark negative space for the separate handwritten title “Blanc de Chine.”

PHYSICS
Water, sail, fabric, hands and porcelain carry real mass and contact. Every handoff completes contact before release. White glaze remains the same warm material under different lights; it never changes into pure glowing white.

LIGHTING
Lighting changes by period location but preserves the same glaze response: warm humid daylight, amber Persian side light, cool European window light, precise museum spotlight. No overexposed porcelain.

AUDIO
No music. Continuous river-to-sea water bed, sail and rope, quiet room textures and museum air. Narrator speaks exactly: “德化山中的瓷土，经过匠人的手和一千多度的窑火，沿江水到达泉州港，又随海船走向世界。后来，欧洲人给这抹白起了一个名字。” After a short assessment pause, narrator says exactly: “他们叫它——中国白。” Voice is a mature restrained Mandarin documentary register. No other speech.

POSITIVE CONSTRAINTS
One porcelain object is visually dominant in each shot. No duplicated hands, no stereotyped costumes, no random letters. Reserve the final two seconds for the post-produced “Blanc de Chine” overlay.
```

### 视频组8｜02:30–02:48｜18s

**平台参数：** Seedance 2.5；参考生视频；18秒；9:16；开启同步音频。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_dehua_workshop_modern` | 图片 | 当代工坊空间、工位、窗光、窑火位置 | 原图人物 | 全程 |
| `@char_ceramist_modern_base` | 图片 | 瓷艺师身份、手、服装 | 角色图背景 | 0–18s |
| `@char_girl_modern_base` | 图片 | 女孩身份、服装 | 角色图背景 | 0–18s |
| `@crowd_modern_artisans` | 图片 | 工匠差异与工艺姿势 | 排列构图 | 2–9s |
| `@prop_white_clay_lump` | 图片 | 瓷泥材质、尺度 | 产品照背景 | 9–18s |

```text
SCENE CONTEXT
Back in contemporary Dehua, the young ceramic artist leads the girl through a working studio. Ancient gestures continue in modern hands; the artist gives the girl a piece of white clay, and the child opens her palm like the Guanyin hand.

ACTIVE REFERENCES
Use @loc_dehua_workshop_modern for workshop geography, workstations, north-window light and background kiln position. Use the two character references only for identity, body, hands and wardrobe. Use @crowd_modern_artisans for six distinct workers and craft postures. Use @prop_white_clay_lump for the exact clay material and palm scale.

GEO SPATIAL LAYOUT
Shared worktable center; entry foreground frame-left; craft stations run left-to-right; kiln doorway background center-right. Girl walks beside the artist along the front visitor lane without entering active machinery space.

FORMAT MODE
Controlled montage inside one stable room, ending in a continuous close performance beat.

ACTION TIMING
0:00–0:02 — The artist and girl enter from foreground frame-left and stop beside the shared worktable. The girl's eyes scan the working hands before her head follows.
0:02–0:09 — Seven short craft inserts in exact process order, each one action only: clay washing, wheel throwing, hand shaping, carving, trimming, glazing, loading the kiln. Six distinct artisans perform with real contact, residue and tool weight; no synchronized movement.
0:09–0:12 — Return to the artist. She pinches off one palm-sized piece of fine white clay, checks its softness between both hands and places it into the girl's open right palm from below.
0:12–0:15 — The girl studies the clay. Her thumb first curls protectively around it, then her shoulders lower and the fingers slowly open until her palm faces outward. The clay remains supported at the base of her fingers.
0:15–0:18 — Warm kiln light reaches her face while cool window light remains primary. Her open palm aligns in composition with the remembered Guanyin hand. The artist watches without speaking; her eyes soften before a small breath releases.

PHYSICS
Every process shows tool contact and material response: water drains, clay rotates with wheel inertia, tools remove real ribbons, glaze coats by gravity, kiln furniture carries weight. The clay lump compresses slightly in the girl's palm and does not float or change shape spontaneously.

LIGHTING
Soft north-window daylight from frame-left remains primary. Restrained warm kiln light from deep background adds a rim at the final beat but never replaces the daylight logic. Clear natural catchlights in both faces.

AUDIO
No music. Continuous modern workshop room tone, water, wheel hum, wet clay, carving, trimming, glaze drip, kiln door and quiet fire. Narrator says exactly: “何朝宗的印款留在瓷上。” During the final open-palm image, narrator says exactly: “他的手，留在每一双接过来的手上。” No character dialogue.

CHARACTER ACTING
The artist's objective is to let the girl understand through touch, so she does not explain; her tactic is a careful handoff. The girl's curiosity becomes responsibility: quick scanning settles into slow controlled fingers once the clay is entrusted to her. Neither performs a broad smile.

POSITIVE CONSTRAINTS
Exactly one girl, one young ceramic artist and six background artisans. One clay lump in the girl's right palm. No extra children, no duplicate workers, no subtitles or random text.
```

### 视频组9｜02:48–02:55｜7s

**平台参数：** Seedance 2.5；参考生视频；7秒；9:16；关闭生成字幕，片尾文字后期叠加。

#### 当前激活参考素材

| 引用 | 模态 | 继承内容 | 不继承内容 | 时段 |
|---|---|---|---|---|
| `@loc_dehua_mountains_misty` | 图片 | 群山、雾、烟囱、清晨光 | 原图构图 | 0–3s |
| `@loc_ancient_kiln_ruins` | 图片 | 古窑残壁、材质、雾 | 原图机位 | 2–4s |
| `@prop_guanyin_finished` | 图片 | 最终瓷像身份、釉色、手势 | 产品照背景 | 4–6s |

```text
SCENE CONTEXT
A brief epilogue joins Dehua's mountains, kiln ruins, living workshop smoke and the finished white porcelain before black.

ACTIVE REFERENCES
Use @loc_dehua_mountains_misty for mountain layers, valley mist and one modern workshop chimney. Use @loc_ancient_kiln_ruins for the exact damp brick ruin material. Use @prop_guanyin_finished for the same sculpture seen throughout the film. Do not inherit reference framing.

FORMAT MODE
Four-shot controlled epilogue with hard match cuts. No generated typography.

ACTION TIMING
0:00–0:02 — High aerial glides over layered Dehua mountains as mist flows slowly through valleys.
0:02–0:03.5 — Match cut through mist to ancient kiln brick ruins; a thin modern chimney plume rises beyond them, joining past and present in one frame.
0:03.5–0:06 — Camera descends to the finished Guanyin figure. One soft band of light travels across the warm ivory glaze, revealing the open hand and lowered eyes without making the porcelain glow.
0:06–0:07 — Clean cut to full black. Hold silence-ready black for the separate titles.

PHYSICS
Mist and smoke move in one consistent light wind direction. Camera has stable aerial mass. Traveling light follows the curved porcelain surface and does not alter sculpture geometry.

LIGHTING
Soft overcast dawn over mountains and ruins; controlled side light on porcelain. Preserve warm ivory highlights and readable shadow detail.

AUDIO
No music and no speech. Distant mountain wind, very faint kiln breath, then clean silence at black.

POSITIVE CONSTRAINTS
No people, no extra statues and no generated letters. After generation, overlay exact titles in order: “千年窑火　一脉传承”, then “世界陶瓷之都　德化”.
```

## 最终连续性检查

- 总时长：16 + 26 + 18 + 18 + 29 + 24 + 19 + 18 + 7 = 175秒，等于2分55秒。
- 全部原台词均已进入对应视频组的 AUDIO：小女孩1句、窑工1句、阿泉2句、何朝宗4句、旁白4句。
- 同一瓷像的脸、衣纹、比例和最终手势保持同一资产身份；只在未烧错误手、未烧修复手、刚出窑和成瓷状态间切换。
- 何朝宗与阿泉的基础身份不随窑火状态重新生成，只做汗、灰、疲态和火光的局部状态编辑。
- 作坊和龙窑分别使用固定GEO地图；窗口、门、工作台、窑口、摄影机安全侧和光线方向跨组不变。
- 片中需要准确拼写的三类文字全部作为独立后期文字资产处理，视频提示词只保留构图空间。
- 每个视频组只列当前激活参考，没有把未出镜角色、旧状态或无关场景带入提示词。
