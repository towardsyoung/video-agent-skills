# Acting and Voice Assets

Use this reference for recurring speaking characters. Identity, acting, voice, wardrobe, and temporary visual state are separate sources of truth.

Write all generated acting profiles and voice prompts in Chinese unless the user explicitly requests another language.

## Acting Master Profile

Write one 150–220 word flowing paragraph per recurring character. It describes permanent, observable behavior that can be adapted to any scene.

Include:

- Age range, build, posture, center of gravity, and physical wear that reveal biography.
- The character's persistent inner drive, immediately translated into physical behavior.
- Vocal register, tempo, delivery manner, and how delivery changes under pressure.
- One signature physical habit with its trigger.
- One stress habit with its trigger.
- What the character does to conceal vulnerability.
- Default facial mask and the precise event that cracks it.
- Eye life: gaze targets, micro-saccades, blink quality, eyes leading the head, and live catchlights.
- A named gait with weight, rhythm, foot placement, torso and arm behavior.
- One conditional transformation beginning with `However, when ...`.
- At most one person, animal, or object that genuinely softens the character when the story supports it.

Do not include wardrobe, temporary wounds, camera, lighting, or color. Every behavior must be visible or audible. Replace `nervous` with swallowing, breath, gaze, hand, posture, or tempo behavior.

Template order:

```text
角色表演：[角色名]。[用身体与姿态体现人物经历]。[把长期内在驱动力转化为可见动作]。声音特征：[音域、音色、语速、表达方式以及压力下的变化]。关键身体习惯与细小动作：[习惯及触发条件；压力习惯及触发条件；掩饰脆弱的动作；日常面部伪装及被打破的准确时刻]。眼神生命力：[注视目标、微小扫视、眨眼方式、眼神光，以及眼睛如何先于头部体现思考]。行走方式：[命名步态及其重心、节奏、落脚、躯干和手臂动作]。然而，当[触发条件]时，[可观察的行为转变]。[可选：唯一真正让角色软化的人、动物或物件]。
```

## Fixed Voice Prompt

Write one compact voice identity of one or two sentences. It is pasted verbatim every time the character speaks and omitted when the character is silent.

```text
“一位[年龄段]、带有[地域或口音特征]的说话者。[音色与音域]；[语速与表达习惯]；[压力下如何变化，但声音身份保持不变]。”
```

Do not adapt the fixed voice prompt per scene. Scene-level acting may change pace, breath, tactics, and intensity, but must stay compatible with this voice identity.

## Scene Adaptation Contract

The asset pack stores the master profile. The storyboard or video prompt rewrites only the relevant behaviors for the current moment:

- Current objective: an action verb aimed at a specific partner.
- Obstacle and cost of failure.
- Current tactic and visible tactic change.
- Physical task or hand business.
- Reaction beginning before the partner finishes when appropriate.
- Assessment pause containing thought or decision.
- Gaze target, blink change, breath, posture, distance, and status shift.
- State inertia carried from the prior beat.

Transform a physically impossible habit rather than deleting its energy. A pacer forced to sit may transfer the same rhythm into swaying, finger tapping, paper tearing, or a restless foot.
