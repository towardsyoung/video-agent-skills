# Asset Prompt Rules

Use this reference when writing generation or edit prompts for characters, locations, props, crowds, or state variants.

## Shared Rules

- Write all prompt content in Chinese unless the user explicitly requests another language. Structural labels such as `CHANGE`, `PRESERVE EXACTLY`, `ONLY CHANGE`, and `GEO SPATIAL LAYOUT` may remain in English.
- Write coherent natural prose, not keyword stacks.
- Use positive descriptions for generation prompts. Use explicit removal only for edit operations and always describe what fills the removed area.
- Keep aspect ratio, resolution, quality, seed, Soul ID, and other UI settings outside prompt prose.
- Prefer concrete materials, visible light direction, physical wear, and measurable composition.
- Keep a project-wide visual register consistent, but do not force cinematic grading into neutral character sheets.

## Task Routing

Use this routing table during the mandatory style-and-model checkpoint. Recommend rather than require:

| Asset task | Preferred route |
|---|---|
| Manual photoreal character sheet | Higgsfield Soul 2.0 |
| Automatic casting sheet | Cinema Studio AI Cast |
| Location or cinematic environment | Higgsfield Soul Cinema |
| Prop or product-style object | Nano Banana Pro or GPT Image |
| Local change to an approved frame | Nano Banana Pro first |
| Texture repair only | Seedream texture pass |
| Finest local repair or location reverse view | GPT Image as fallback |

Honor the user's selected tool when it can perform the task. Do not turn this routing table into a platform dependency.

## Character Sheet

For a Seedance-oriented manual photoreal sheet, default to:

- Three views of the same real person.
- A large head-and-shoulders portrait in 3/4 view as the primary identity source.
- A headless front full-body view to preserve clothing and proportions without supplying a tiny competing face.
- A back full-body view.
- Flat neutral mid-grey background.
- Soft, even working light with one readable direction.
- Real untreated skin, visible pores, natural asymmetry, and a small live catchlight in each visible eye.
- Neutral poses and identical baseline wardrobe across views.

Use a conventional full-body front view with the head included only when the user or target model requires it. In either version, keep one large portrait as the sole high-detail face source.

Template:

```text
三张同一位真人的摄影棚照片，组合成一张整洁的影视选角设定图，背景为平整的中性灰。最大画面是头肩部四分之三侧肖像，面部略微偏离正面；保留自然面部不对称、未经磨皮的真实皮肤与可见毛孔，双眼湿润有生命感，每只可见眼睛里保留一个小而清晰的眼神光。较小的正面全身服装与比例视图只展示颈部以下至鞋子，不出现头部。较小的背面全身视图展示相同身体、发型轮廓和完全一致的服装背面。单侧柔和均匀工作光，自然衰减，中性色彩，不做美容修饰。[稳定身份锚点]。[基础服装与显著特征]。所有画面保持同一真人身份、身体比例、材质和服装一致。
```

Do not place wounds, wetness, blood, dirt, or alternate costumes in the base prompt unless they are permanent identity features.

## Character State Variant

Generate the base first. Create each temporary state from the approved original with one local edit.

```text
编辑已确认的角色资产：[一句话状态目标]。

CHANGE:
[只描述可见状态变化，包括准确方位、尺寸、材质表现和影响区域。]

PRESERVE EXACTLY:
- 完整保留面部身份、五官比例、自然不对称与皮肤细节
- 完整保留发型、身体比例、基础服装与永久特征
- 完整保留姿势、构图、背景与摄影机位置
- 完整保留原有光线方向、阴影、色彩与纹理

ONLY CHANGE:
[重述唯一状态变化]。除此之外全部保持不变。
```

If several changes are independent, use separate passes or separate state assets. Do not repeatedly re-render the whole image.

## Location Asset

The base location must teach geography, not act as a decorative poster.

- Use a readable 3/4 perspective with depth.
- Include one or more stable anchors, such as a column, lamp, sofa, doorway, altar, sign, or distinctive window.
- Use one primary light source and one consistent shadow direction.
- Show useful foreground, midground, background, entrances, exits, and movement lanes.
- Keep the base free of people unless a scale figure is required.
- Treat day, night, rain, destruction, and fire as separate state assets.

Template:

```text
[场景名称与身份]的照片级写实四分之三广角建立图，从[摄影机位置与高度]斜向观察。[前景元素]引导至[中景锚点]，远处的[背景边界、入口或出口]具有清晰纵深。固定空间锚点为[列出锚点、相对位置与距离]。唯一主光源是位于[方向]的[光源]，阴影投向[方向]，并在[材质]上形成一致反射。[具体建筑结构、表面材质、磨损和空气状态]。无人空景生产底板，行动通道清楚，空间关系稳定。[已确认的项目视觉体系与色彩]。
```

For a reverse view, explicitly remap every major anchor to its new frame position. A new angle may inherit geography and materials but must not casually redraw the room.

## GEO Map

Write a compact source of truth that stays verbatim across shots in the same location:

```text
GEO SPATIAL LAYOUT
CAMERA SAFE SIDE = 摄影机安全侧
180° AXIS = 180度轴线
ENTRY = 入口位置
PRIMARY ANCHOR = 第一固定锚点
SECONDARY ANCHOR = 第二固定锚点
ACTION ZONE = 主要动作区
BACKGROUND BOUNDARY = 背景边界
PRIMARY LIGHT = 主光源及方向
SHADOW DIRECTION = 阴影方向
```

Do not put character actions in the fixed GEO map. Shot-level blocking refers to its anchors.

## Prop Asset

Create plot-critical props as isolated, readable product-style assets.

```text
[道具名称]的照片级写实四分之三俯拍产品图，单独放置在中性哑光表面上。[准确尺寸或与人体的尺度对比]。[具体材质、表面处理、结构、磨损和功能部件]。[如文字与剧情有关，用引号标明准确文字，并说明字体、字重与颜色]。柔和的定向工作光清楚表现轮廓和表面，不制造戏剧化阴影。没有剧情文字要求的表面保持干净、无品牌。
```

Intact, open, broken, bloodied, concealed, glowing, or hand-scale versions are separate assets when their silhouette or use changes.

## Reference Boundary Text

Use explicit inheritance boundaries in later video prompts:

```text
@实际资产名称：仅继承[人物身份／场景空间／道具形制／动作／运镜／光线／声音]；不继承该参考中的[构图／面部／服装／背景／色彩／节奏]；作用时段为[全程或具体时间段]。
```
