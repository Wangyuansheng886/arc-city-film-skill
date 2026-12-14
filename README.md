# Arc City Film · 圆弧城市宣传片 Skill

> 用一道圆弧，拍出你的家乡。/ One arc, one hometown.

一个给 AI Agent（Muse / Codex 等）用的技能包：把「AI 城市宣传片」里最出效果的圆弧母题，拆成可复用的公式——每镜主体自带凸弧、弧顶锁定画面 50.5% 同一条线、全片硬切零转场、「地名·意象」文案、慢—快—慢节奏，外加一张地标考据检查表，拦住 AI 把本地地标画成外地名胜的常见翻车。

An agent skill for making AI hometown/city promo shorts built on a single visual motif: every shot contains a convex arc, every arc apex is locked to the same invisible line at 50.5% of frame height, and the whole film is hard cuts with zero transitions — so even 0.2-second flash cuts feel continuous.

![淮阳太昊陵拱门](assets/frame-arch-gate.jpg)

![扶沟西瓜](assets/frame-watermelon.jpg)

![周口夜景拱桥](assets/frame-night-bridge.jpg)

<sub>参考实现抽帧：周口版 24 镜 / 21.6 秒。每镜弧顶都锁在画面 50.5% 同一条线上。/ Frames from the Zhoukou reference cut — every arc apex sits on the same 50.5% line.</sub>

## 效果长什么样 / What it looks like

- 15–30 秒，18–36 镜，1920×1080 / 24fps（竖屏亦可）
- 河弯 → 拱门 → 瓜果 → 草帽 → 夜景拱桥：主体一直在换，弧顶位置不变，像同一道弧在变形
- 文案是「地名 · 意象」小字，如「沙颍河 · 一湾月」
- 参考实现：作者的周口版 24 镜 / 21.6 秒（分镜见 `examples/zhoukou-storyboard.md`）

## 怎么用 / Usage

1. 把本仓库放进你的 Agent 技能目录（或直接把 `SKILL.md` 喂给 Agent）；
2. 对 Agent 说：「用 arc-city-film 帮我做一支的圆弧宣传片」；
3. Agent 会先出纸面分镜（镜表+文案+节奏），你确认后再生成——先纸面、后生成，省额度；
4. 生成后按 `docs/landmark-checklist.md` 逐帧核验地标，再发布（记得标注 AI 生成）。

你需要自备：生图/图生视频工具（任意）、剪辑或 ffmpeg、平台曲库音乐。本 Skill 只提供方法、提示词模板与检查表，不含任何第三方素材。

## 仓库结构 / Layout

```
SKILL.md # 技能本体：公式、工作流、提示词模板、失败修法
docs/landmark-checklist.md # 地标考据检查表（交付前必查）
examples/zhoukou-storyboard.md # 示例分镜：周口 24 镜版（脱敏）
assets/ # 参考实现抽帧图
LICENSE # MIT
```

## 为什么做这个 / Why

作者做自己家乡短片时迭代了九版，踩的坑很典型：弧顶不锁线，切起来就乱；AI 把本地电视塔画成了东方明珠；文案只报地名，像旅游 PPT。这个仓库把九版的教训压缩成一页公式和一张检查表，让下一个人一版到位。

## 灵感来源 / Credits

圆弧母题的流行得益于开源社区与创作者教程的传播。本仓库内容为作者实作后的独立总结，未复制任何教程原文、画面或音频素材。

## License

MIT © Wangyuansheng886
