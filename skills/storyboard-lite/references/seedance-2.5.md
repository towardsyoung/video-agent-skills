# Seedance 2.5 Profile

Use this reference for Seedance 2.5 generation, multimodal reference, extension, or timestamp editing.

Write generated prompt content in Chinese unless the user explicitly requests another language. Structural headings may remain in English.

## Capability Snapshot

As documented by ByteDance Seed for Seedance 2.5 on 2026-07-31:

- One generation can be 4–30 seconds.
- The model supports continued extension; the exact number of exposed extension operations may vary by platform.
- One request can accept up to 30 images, 10 video clips, and 10 audio clips, up to 50 materials in total where the platform exposes the full capability.
- It supports multimodal reference, timestamp control, targeted video editing, motion and camera reference, clay-render/white-model guidance, and improved multi-shot continuity.

The active platform UI is the submission authority. If Higgsfield, Jimeng, Doubao, or an API exposes a smaller subset, follow that surface and state the limitation.

## Reference Manifest

Every active material receives a role and a boundary:

| Field | Meaning |
|---|---|
| Reference | Exact platform tag or visibly planned label |
| Modality | image, video, audio, style, storyboard, or clay render |
| Object | Character, location, prop, motion, camera, voice, ambience, or structure |
| Inherit | Exact properties to take from this material |
| Do not inherit | Likely contaminating properties to ignore |
| Active interval | Whole group or exact time range |

Examples:

```text
ACTIVE REFERENCES
@林小满：仅继承面部身份、身体比例和基础服装；不继承背景、构图或光线；作用时段为全程。

@林家客厅：仅继承客厅空间关系、材质、家具身份和锚点位置；不作为起始帧，不继承原参考的机位或调色；作用时段为全程。

@奔跑动作参考：仅继承身体力学、接触时间和摄影机节奏；不继承表演者身份、服装或地点；作用时段为0:04–0:08。

@林小满声音：仅继承音色、口音和表达身份；只说剧本中引用的原台词，不继承无关话语或背景噪声；作用时段为林小满说话时。

@客厅走位白模：仅继承摄影机路径、人物走位、主体运动轨迹和景别变化；不继承人物身份、材质、光线或氛围；作用时段为全程。
```

Inside `ACTIVE REFERENCES`, keep exactly one asset assignment per line. Repeat an important reference assignment in the relevant timing block when precision matters. Never list inactive references merely because capacity remains.

## Duration Strategy

These ranges guide shot/beat pacing, not one-group-per-shot assignment. Follow the main skill’s Assemble Video Groups workflow and Unified Video-Group Prompt for all generation/reference groups. Short multi-shot groups are valid; 20 seconds is not a minimum for cuts.

- 4–8s: micro-performance, reaction, single line, single action.
- 6–12s: two-person exchange, one tactic change, one physical interaction.
- 10–18s: full dramatic beat or continuous blocking.
- 15–30s: low-complexity long take or explicitly controlled multi-shot narrative.
- 20–30s: multiple linked shots only when cuts, continuity, reference roles, and timing are explicit.
- 4–12s segments: complex combat, hand interaction, prop exchange, collision, or crowded staging.

Longer clips need fewer simultaneous variables, not denser prose. Each timing block has one primary action goal and at most three short action sentences.

## Long-Form Structure

For a continuous take:

- First frame already contains the required subject and readable geography.
- Every movement has a destination and physical motivation.
- Use occlusion, doorway passage, body wipe, foreground object, or motivated camera arc for major reframing.
- Preserve identity, voice, prop state, light direction, and spatial anchors through the entire take.

For a controlled multi-shot sequence:

- Declare every cut, cut type, duration, active subjects, lens/camera behavior, and first frame.
- Use hard or explicitly motivated cuts.
- A new shot does not reset action or character state.
- Do not let the model invent extra montage shots.

## Extension

The source clip determines the continuity truth. Describe only the newly generated interval:

```text
EXTEND @原视频 by [时长]。
SOURCE END STATE: [人物位置、身体朝向、视线、呼吸、双手、道具、伤势、光线和声音空间]。
NEW INTERVAL:
0:00–... [只描述新增动作]。
CONTINUITY LOCK: 完整保留源视频结尾的人物身份、服装、空间关系、摄影机安全侧、光线方向、环境声音与动作惯性。
```

Do not retell the entire source clip or introduce a new opening state.

## Timestamp Edit

Use one focused change:

```text
只编辑 @原视频 的0:08–0:11。

CHANGE:
[一个明确的人物、动作、物体、摄影机、声音或剧情修正。]

PRESERVE EXACTLY:
- 完整保留0:00–0:08以及0:11之后的内容
- 完整保留所有未受影响的人物身份、对白、节奏、运动、地点、光线、道具、声音和色彩

ONLY CHANGE:
[重述唯一修改内容]。
```

If several independent corrections are needed, use separate edit passes.

## Sources

- ByteDance Seed announcement: https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5
- ByteDance Seed model page: https://seed.bytedance.com/en/seedance2_5
- Higgsfield surface: https://higgsfield.ai/seedance/2.5
