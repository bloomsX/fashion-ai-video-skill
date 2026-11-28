# fashion-ai-video-skill

A Muse skill for motion-control fashion videos. It turns a product photo and a motion reference video into Seedance and Dreamina ready per-scene prompts plus a TikTok and Shopee sales caption.

This skill captures the workflow of the Fashion AI Video Tool Space. Generation itself always happens in the user's own Seedance or Dreamina app. The skill only prepares the prompts, the scenes, and the caption.

## Install

Copy this folder into your custom skills directory as `fashion-ai-video`:

```bash
cp -r fashion-ai-video-skill ~/workspace/custom-skills/fashion-ai-video
```

Or clone the repo and point your agent at it.

## Use it

Send a product photo and a motion reference video (plus a model photo when you have one), then ask for the fashion video prompts. The skill will:

1. Read the product photo and lock the model photo and the product photo as immutable references.
2. Probe the reference video and extract keyframes with ffmpeg.
3. Split the video into scenes of at most 5 seconds each.
4. Build a storyboard, one block per scene: time, shot, camera, motion, keyframes, locked model, locked product, voiceover + VO sync (expression, lips, head), purpose.
5. Write one motion-control prompt per scene, ready to paste into Seedance or Dreamina.
6. Write a sales caption with hashtags for TikTok and Shopee.
7. Run a QC check before delivery.

Output lock: 1080x1920, 60fps, 9:16, vertical. Motion strength 70 out of 100 unless you set another value.

## What is inside

- `SKILL.md` — the full workflow, the scene prompt template, the caption format, and the QC checklist.
- `references/motion-presets.md` — two ready to paste motion presets: Derry "Dance Gesture Ceria" (14.6s, static locked medium shot) and Klan Anime "Pose Elegan + Push-In" (18.6s, slow dolly-in).
- `references/storyboard-example-kemeja.md` — a full storyboard example: a plain white shirt, 3 scenes, 15 seconds, with the storyboard, the scene prompts, and the caption.

## Master prompt

The user's master prompt PRECISE MOTION CONTROL (9 numbered copy boxes: Main Objective, Motion Reference, Character Identity Lock, Movement Synchronization, Realistic Physical Motion, Camera Control, Visual Consistency, Strict Negative Instructions, Final Command) lives in the Fashion AI Video Tool Space. Use it together with the scene prompts when pasting into Seedance or Dreamina.

## License

MIT. See `LICENSE`.
