# video-agent-skills

这个仓库提供一组可复用的短剧创作技能

帮助你把小说、剧本或剧情片段快速转换成更接近生产环节的短剧资产：改编剧本、资产生成提示词、资产状态、分镜表

以及可直接粘贴到即梦、小云雀等 AI 视频平台的视频组提示词。

## 这个项目解决什么

AI 视频生成通常不缺一句提示词，缺的是稳定的前期拆解：

- 小说要先变成可拍的短剧剧本。
- 剧本要拆成镜头、场景、角色、道具和台词。
- 不同视频模型需要不同的时长和引用策略；通用平台可按 4-15 秒组织，Seedance 2.5 支持 4-30 秒和多模态参考。
- 角色外貌、空间关系、伤痕、道具和情绪需要跨镜头保持一致。

`video-agent-skills` 把这些规则沉淀成智能体可调用的技能。你只需要提供原文或剧本，智能体会按规范输出下一步制作需要的结构化内容。

## 技能

| 技能 | 用途 | 主要输出 |
|---|---|---|
| `novel-to-shortdrama-script` | 将中文小说原文改编成短剧剧本 | 改编总纲、分集大纲、集末钩子、场景、台词 |
| `shortdrama-asset-pack` | 将剧本整理成可生成、可复用的资产生产包 | 角色/场景/道具提示词、状态变体、声音、行为档案、GEO 地图 |
| `storyboard-lite` | 将剧本或指定集数拆成 AI 视频生产用分镜 | 草案资产包、场景地图、分镜表、通用或 Seedance 2.5 视频提示词 |

两个制作 Skill 都会先根据剧本推荐视觉风格和模型，等待用户确认后再生成完整内容。全部资产与视频提示词默认使用中文；`SCENE CONTEXT`、`ACTIVE REFERENCES` 等结构标签可以保留英文。`storyboard-lite` 先生成分镜，再将多个连续分镜合成一次模型生成的视频组；每组总时长不超过目标模型与当前平台的实际限制，不默认一镜一组。单镜成组须说明长镜头、复杂动作、场景边界或时长限制等原因。

所有模型统一使用16栏目提示词：`SCENE CONTEXT`、`ACTIVE REFERENCES`、`LOCATION MAP`、`FIRST FRAME AND SPATIAL BLOCKING`、`FORMAT MODE`、`OPTICS`、`CAMERA`、`ACTION TIMING`、`PHYSICS`、`LIGHTING`、`AUDIO`、`CHARACTER ACTING`、`STYLE`、`QUALITY`、`POSITIVE CONSTRAINTS`。每组先列分镜编号和组内时间映射，再输出一份完整提示词；多镜头在组内明确切点和连续性。

例如：S01为4秒、S02为3秒、S03为5秒，可合成12秒的G01，切点在4秒和7秒，前提是目标平台支持该时长与切镜控制。

完整规范示例：[三分镜合成一个视频组](skills/storyboard-lite/references/video-group-example.md)。

## 典型流程

1. 用 `novel-to-shortdrama-script` 把小说片段改编成短剧剧本。
2. 用 `shortdrama-asset-pack` 或 `storyboard-lite` 读取剧本，先获得视觉风格、资产模型、视频模型和画幅建议。
3. 确认或修改推荐方案；确认前 Skill 不会继续生成资产或视频提示词。
4. 生成角色、场景和道具提示词，拆分状态资产，并建立声音、行为档案、资产标识和场景 GEO 地图。
5. 平台上传后，把以剧本实际名称建立的建议标识映射为真实 `@tag`，例如 `何朝宗` 使用 `@何朝宗`。
6. 用 `storyboard-lite` 读取剧本和资产包，生成分镜、视频组划分表，再按模型与平台上限合组并输出完整提示词。
7. 根据生成结果回到视频组，只修改一个变量；复杂镜头持续失败时拆镜头、减动作或换机位。

## 示例

当前视频组格式示例：[三分镜合组](skills/storyboard-lite/references/video-group-example.md)。

历史完整示例（视频组格式与截图为旧版，当前规范以上述示例和 SKILL.md 为准）：

- [storyboard-lite-family-entrepreneurship.md](example/storyboard-lite-family-entrepreneurship.md)

这个示例展示了 `storyboard-lite` 如何把一段现代都市家庭冲突创业短剧，生成：

- 自动提取资产清单
- 分镜表
- 可直接粘贴到 AI 视频平台的视频组提示词

示例截图：

![自动资产清单](example/img/asset.png)

![分镜表](example/img/story_board.png)

![视频组提示词](example/img/video_prompt.png)

## 快速开始

安装后，在支持技能的智能体中直接调用：

```text
使用 $storyboard-lite，根据下面这段剧本生成分镜表和可直接粘贴到视频平台的视频组提示词：
女主推开办公室门，看见桌上的合同。老板说：“你终于来了。”
```

如果你从小说开始：

```text
使用 $novel-to-shortdrama-script，把下面这段小说改编成 3 集短剧剧本，每集 1 分钟：
女主被继母逼着替妹妹嫁给传闻中毁容的总裁。婚礼当天，她发现总裁竟是三年前救过她的人。
```

然后把生成的剧本继续交给 `storyboard-lite`：

```text
使用 $storyboard-lite，根据下面这段剧本生成分镜表和可直接粘贴到视频平台的视频组提示词：
...
```

如果需要先生产和锁定资产：

```text
使用 $shortdrama-asset-pack，先根据下面的剧本推荐视觉风格与模型并等待我确认；确认后生成角色、场景、道具资产提示词，拆分状态资产，并输出声音档案、行为档案和 GEO 地图：
...
```

生成 Seedance 2.5 分镜与长视频提示词：

```text
使用 $storyboard-lite，目标模型为 Seedance 2.5。根据下面的剧本和资产包生成分镜，并按镜头复杂度在 4-30 秒内组织视频组；明确每张图片、视频、音频和白模参考的用途：
...
```

## Seedance 2.5 支持

Seedance 2.5 模式包括：

- 单次 4-30 秒视频组，时长由镜头复杂度决定，不默认追求 30 秒。
- 最多 30 张图片、10 段视频和 10 段音频的能力档案；实际提交以当前平台界面为准。
- 为每个参考素材写明继承内容、不继承内容和作用时段。
- `ACTIVE REFERENCES` 中每个资产单独占一行，不把多个资产合并成一段。
- 支持图片、动作视频、声音、风格、故事板和白模/Clay Render 参考。
- 支持首帧占位、受控多镜头、延长和按时间段局部编辑提示词。
- 角色身份、临时状态、固定声音、行为主档案和当前场景表演分开管理。

## 安装

在本仓库目录下运行：

```bash
./install.sh
```

安装脚本会为 `skills/` 下的每个 skill 创建软链接。后续你在本仓库中修改 skill，各个智能体运行环境会通过软链接使用最新版本。默认安装位置：

- Codex: `~/.codex/skills/<skill-name>`
- Claude Code: `~/.claude/skills/<skill-name>`
- OpenClaw: `~/.openclaw/skills/<skill-name>`
- 共享智能体目录: `~/.agents/skills/<skill-name>`

也可以手动创建软链接：

```bash
ln -s /path/to/video-agent-skills/skills/novel-to-shortdrama-script ~/.codex/skills/novel-to-shortdrama-script
ln -s /path/to/video-agent-skills/skills/shortdrama-asset-pack ~/.codex/skills/shortdrama-asset-pack
ln -s /path/to/video-agent-skills/skills/storyboard-lite ~/.codex/skills/storyboard-lite
```

如果你之前安装过旧路径，重新运行 `./install.sh` 可以刷新软链接。某些智能体会在会话开始时读取 skill 列表，安装或更新后建议开启新会话确认生效。

## 使用方式

Codex：

```text
使用 $novel-to-shortdrama-script，把这篇小说改编成 12 集短剧剧本，每集 2 分钟：
...

使用 $storyboard-lite，根据下面这段剧本生成分镜表和可直接粘贴到视频平台的视频组提示词：
...
```

Claude Code：

```text
/novel-to-shortdrama-script
把这篇小说改编成 12 集短剧剧本，每集 2 分钟：
...

/storyboard-lite
根据下面这段剧本生成分镜表和可直接粘贴到视频平台的视频组提示词：
...
```

OpenClaw：

```text
使用 novel-to-shortdrama-script，把这篇小说改编成 12 集短剧剧本，每集 2 分钟：
...

使用 storyboard-lite，根据下面这段剧本生成分镜表和可直接粘贴到视频平台的视频组提示词：
...
```

## 预期输出

`novel-to-shortdrama-script` 会输出：

- 改编策略和核心卖点
- 分集大纲和集末钩子
- 可拍摄的短剧场景
- 角色台词和关键动作

确认视觉风格与模型后，`shortdrama-asset-pack` 会输出：

- `统一资产标识字典`：使用剧本实际名称建立 `@资产名`，并区分建议标识、真实平台标签和资产 ID。
- `角色资产`：角色图生成提示词、身份锚点、状态变体、固定声音和行为主档案。
- `场景资产`：场景生成提示词、固定锚点、光线方向、GEO 空间地图和状态变体。
- `道具资产`：道具生成提示词、材质、比例、文字和状态变体。

`storyboard-lite` 会输出：

- `自动提取资产清单`：角色、场景、道具、状态与剧本原名资产标识，不生成平台资产 ID。
- `资产生产包（草案）`：没有提供正式资产包时自动生成，不再只给简短描述词。
- `场景 GEO 地图`：固定锚点、轴线、摄影机安全侧和主光方向。
- `分镜表`：增加角色状态、可见表演指令、躯干朝向与视线目标。
- `视频组划分`：连续分镜编号、组内时间映射、总时长与分组依据；单镜例外需说明原因。
- `视频组列表`：每组一份统一16栏目提示词，时长遵守已核实的模型与平台上限；未知上限时标为暂定。

## 仓库结构

```text
video-agent-skills/
  example/
    storyboard-lite-family-entrepreneurship.md
    img/
      asset.png
      story_board.png
      video_prompt.png
  skills/
    novel-to-shortdrama-script/
      SKILL.md
      agents/
        openai.yaml
    shortdrama-asset-pack/
      SKILL.md
      references/
        asset-prompts.md
        acting-and-voice.md
      agents/
        openai.yaml
    storyboard-lite/
      SKILL.md
      references/
        seedance-2.5.md
        directing-and-continuity.md
      agents/
        openai.yaml
  install.sh
  README.md
```

## 验证

安装后可以用下面的最小样例确认 `storyboard-lite` 是否生效：

```text
使用 $storyboard-lite，根据下面这段剧本生成分镜表和可直接粘贴到视频平台的视频组提示词：
女主推开办公室门，看见桌上的合同。老板说：“你终于来了。”
```

你应该先看到：

- 智能体根据剧本推荐视觉风格、资产模型、视频模型、画幅与时长策略，并等待确认。

确认方案后，你应该看到：

- 输出包含 `## 自动提取资产清单`。
- 输出包含 `## 资产生产包（草案）` 和可直接使用的资产生成提示词。
- 输出包含每个场景的 `GEO SPATIAL LAYOUT`。
- 输出包含 `## 分镜表`。
- 输出包含 `## 视频组列表`。
- 分镜表中的表演指令包含目标、阻力、策略或可见行为，而不只是情绪词。
- Seedance 2.5 模式包含平台参数、当前激活参考素材、首帧站位、时间码、物理、灯光、声音和角色表演。
- 全部提示词默认使用中文；`ACTIVE REFERENCES` 中每个资产单独换行。
- 资产建议标识使用剧本实际名称，例如 `@何朝宗`，不使用 `@char_he_chaozong_base`。

## 卸载

删除安装脚本创建的软链接即可：

```bash
rm ~/.codex/skills/novel-to-shortdrama-script
rm ~/.codex/skills/shortdrama-asset-pack
rm ~/.codex/skills/storyboard-lite
rm ~/.claude/skills/novel-to-shortdrama-script
rm ~/.claude/skills/shortdrama-asset-pack
rm ~/.claude/skills/storyboard-lite
rm ~/.openclaw/skills/novel-to-shortdrama-script
rm ~/.openclaw/skills/shortdrama-asset-pack
rm ~/.openclaw/skills/storyboard-lite
rm ~/.agents/skills/novel-to-shortdrama-script
rm ~/.agents/skills/shortdrama-asset-pack
rm ~/.agents/skills/storyboard-lite
```

## 说明

这些 skill 是独立的，不依赖任何特定项目、应用、仓库、API 或外部资产数据库。
