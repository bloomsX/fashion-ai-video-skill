---
name: fashion-ai-video
description: Build motion-control fashion video storyboards, prompts, and sales captions from a product photo and a reference video. Produces Seedance and Dreamina ready per-scene prompts at 1080x1920 60fps 9:16 plus a TikTok and Shopee sales caption. Use this skill whenever the user sends a product photo, a model photo, or a motion reference video for a fashion video, asks for motion control prompts, Seedance prompts, a fashion video workflow, a storyboard, or a sales caption for a fashion product, even if they do not name the skill.
---

# Fashion AI Video

This skill captures the workflow of the Fashion AI Video Tool Space (`fashion-ai-video-tool`). It turns a product photo and a motion reference video into ready to paste Seedance or Dreamina prompts plus a sales caption. Generation itself always happens in the user's own Seedance or Dreamina app. This skill only prepares the prompts, the scenes, and the caption.

## When to use it

- The user sends a product photo, a model photo, or a reference video and wants a fashion video from it.
- The user asks for a motion control prompt, a Seedance prompt, or a Dreamina prompt for a fashion product.
- The user asks for a sales caption for a fashion product for TikTok or Shopee.
- The user asks for a motion preset, a keyframe breakdown, or a scene split of a reference video.
- The user asks to run the Fashion AI Video Tool workflow in chat instead of opening the Space.

## Inputs you need

- A product photo. This is the item being sold. If the user only sends a model photo, use the outfit the model wears as the product and say so plainly.
- A motion reference video. This is the movement blueprint. Note its duration and frame rate with ffprobe before you split scenes.
- A model photo (optional). This locks the identity and the face in every scene.
- Product name, category, price, and target platform (TikTok, Shopee, or both) when the user gives them. Ask only when a missing value would change the prompts or the caption.

## Output lock

- Resolution 1080x1920 (1080p), frame rate 60fps, aspect 9:16, vertical.
- Motion strength 70 out of 100 unless the user sets another value.
- Every scene prompt carries the output lock in its own text.
- Every scene is at most 5 seconds long.
- The output lock travels with the model lock and the product lock into every scene prompt.

## Locks

- Lock the model photo and the product photo before you build anything. They are immutable references for the whole video.
- Model lock: the model photo locks the face, the hairstyle, the hair colour, the head shape, the body proportions, the glasses, and the accessories. Use the exact model in every scene. Never redesign, reinterpret, replace, or modify the model.
- Product lock: the product photo locks the exact item, its colour, its material, its details, and its style. Use the exact product in every scene. Never change its colour, its style, or its details.
- The lock changes only when the user sends a new photo. A new scene never changes the lock.
- VO sync lock: the facial expression, the lip movement, and the head movement stay in sync with the voiceover. The expression matches the voiceover tone in each scene. The lips move with the spoken voiceover words. The head nods and tilts on the voiceover emphasis. When a scene has no voiceover, skip the lip sync and keep the expression and the head movement from the reference.
- Every storyboard block and every scene prompt names the locked model and the locked product.

## Workflow

### 1. Read the product photo

- Name the product, its category, its colour, its material, and its visible details.
- List 3 to 5 selling points in plain words. Keep each point to one observable fact.
- If the photo shows the model wearing the product, describe the outfit as the product.

### 2. Probe the reference video

- Run ffprobe and record duration in seconds and frame rate.
- The video sets the total length. Do not invent a longer video.

### 3. Extract keyframes

- Extract stills with ffmpeg, spread evenly across the video, about 2 keyframes per scene.
- Name each keyframe by its timestamp in seconds with one decimal.
- Read the keyframes and describe the pose, the hand position, the head direction, and the camera framing in each one.

### 4. Split the video into scenes

- Cut the duration into scenes of at most 5 seconds each.
- Number the scenes in order. Give each scene a start time, an end time, a shot type, and a short title.
- Each scene uses the 2 keyframes that fall inside its time range.

### 5. Build the storyboard

- Build the storyboard after the scene split and before you write the prompts.
- Write one block per scene. Each block names the time range, the shot type, the camera movement, the motion and the poses, the keyframe timestamps, the locked model, the locked product, the voiceover script, the expression, the lip sync, and the head movement for the voiceover, and the purpose of the scene.
- The voiceover is the host speaking in Bahasa Indonesia. It explains the product advantages, the motif, the fabric texture, the styling, and the host's own take. Keep one idea per scene and time it to the scene length.
- The voiceover and the caption share the same selling points but use different words.
- Shot types to use: Full body for the opening pose and the main movement, Medium shot for the closing pose, Close-up for a product detail.
- Name the camera movement in every scene. Camera movement is required in every shot. Only zoom in and zoom out are banned.
- Give each scene one job. Scene 1 hooks the viewer. Scene 2 shows the fit and the movement. Scene 3 shows the detail and closes the video.
- When there is no reference video, the storyboard defines the poses. Write the poses from the product, not from a video.
- When there is no reference video, generate one still image per key pose from the locked model photo and attach the stills with the prompts. The generator needs the model photo and the key poses as images, not only as text.
- Read `references/storyboard-example-kemeja.md` for a full example: a plain white shirt, 3 scenes, 15 seconds, with the storyboard, the scene prompts, and the caption.

### 6. Write one prompt per scene

- Use the template below. Fill every field from the real inputs. Do not invent poses, outfits, or camera moves that are not in the reference.
- Keep the model identity and the face consistent in every scene.
- Keep the exact outfit from the product photo. Do not change its colour or its style.
- Name the camera movement in every scene. Camera movement is required in every shot. Only zoom in and zoom out are banned.
- Deliver one prompt per copy box so the user can paste each scene separately.
- When a scene has a voiceover, add the sync clause to the prompt: lips move in sync with the spoken voiceover, facial expression matches the voiceover tone, head nods in sync with the voiceover emphasis.

Scene prompt template:

```
Motion Control mode, motion strength 70/100: replicate the reference video from START to END as precisely as possible, matching the key poses at Ts and Ts, pose, gestures, rhythm, timing, and camera direction exactly. Keep the same model identity and face consistent throughout, wearing the exact PRODUCT from the product photo, do not change its color or style, SELLING POINTS in one clause. Follow the reference background and camera movement. Output 1080x1920, 60fps, 9:16, photorealistic, smooth realistic motion, no morphing, no extra fingers, vertical 9:16
```

- For the first scene, use "replicate the reference video from START to END as precisely as possible".
- For later scenes, start with "continuing seamlessly from the previous segment and matching the key poses at Ts and Ts".
- Shot types to use: Full body for the opening pose and the main movement, Medium shot for the closing pose.

### 7. Write the sales caption

- Open with a question that names the product and its main appeal.
- Write 3 to 4 short lines, one selling point per line, in plain words.
- Close with a call to action that points to the yellow cart or the link in bio.
- Add 5 to 7 hashtags. Start with the product and the category, then daily use, then formal use, then outfit and fashion tags.
- Keep the whole caption in Bahasa Indonesia unless the user asks for another language.

### 8. Run the QC check before delivery

- The face and the outfit stay the same in every scene.
- The model and the product match the locked photos in every scene.
- The outfit colour and style match the product photo.
- The keyframe timestamps fall inside their scene's time range.
- Every prompt carries 1080x1920, 60fps, and 9:16.
- The caption names the real product and the real selling points.
- Fix anything that fails before you deliver. Do not deliver a prompt you have not checked.

## Motion presets

- Read `references/motion-presets.md` when the user wants a preset or when a reference video matches one of them.
- Preset 1 is Derry, Dance Gesture Ceria, 14.6 seconds, static locked medium shot, cheerful rhythmic hand gestures.
- Preset 2 is Klan Anime, Pose Elegan plus Push-In, 18.6 seconds, slow dolly-in from medium-full shot to close-up, graceful posing.
- Each preset carries its own ready to paste Seedance prompt plus a negative prompt. Use the preset prompt as the base and swap in the user's own product and model.

## Master motion control prompt

- The user's master prompt PRECISE MOTION CONTROL lives in the Fashion AI Video Tool Space, in the Motion Control Tools section, split into 9 numbered copy boxes.
- Its first boxes, verbatim in structure: Main Objective (recreate the motion, actions, body movements, gestures, timing, rhythm, and camera movements from the reference video as accurately as possible, using the provided reference image as the exact visual identity and appearance source), 1 Motion Reference highest priority (use the reference video as the primary motion blueprint and reproduce exact body movements, poses, head direction, facial expressions, arm, hand, finger, leg, and foot movements, speed, rhythm, timing, transitions, start and end positions, and camera movement, framing, perspective, and shot composition), 2 Character Identity Lock absolute priority (use the reference image as the exact character identity and preserve face, hairstyle, hair colour, head shape, body proportions, clothing, accessories, colours, textures, and unique details, and never redesign, reinterpret, replace, or modify the character), 3 Movement Synchronization (follow the reference video frame by frame as closely as the model allows, match timing, direction, positioning, gestures, and transitions, add no extra movements, invent no new actions, skip no important movements).
- Use the master prompt together with a scene prompt when the user pastes into Seedance or Dreamina. The scene prompt carries the timing and the poses. The master prompt carries the rules.

## Negative prompt

- Use this negative prompt on every scene unless the user gives another one: no identity changes, no face swapping, no clothing changes, no body proportion changes, no additional characters, no invented gestures, no random camera movements, no distorted hands, no extra fingers, no lips out of sync with the voiceover, no frozen face, no random head movements.
- Add the standing character rule to every video prompt: no costume changes, no different glasses colour, no distorted faces, no extra fingers.

## Delivery format

- Give one scene prompt per copy box, in order, each in its own code block.
- Give the storyboard first, one block per scene, before the prompt boxes.
- Give the voiceover script with each scene block, in Bahasa Indonesia.
- Give the sales caption in its own code block.
- Give the keyframe list as timestamps with one line of pose description each.
- Say the total scene count, the video duration, and the output lock in one short line before the boxes.
- In chat, answer in Bahasa Indonesia. In files, write prompts and captions in English, and keep notes in Bahasa Indonesia.

## Working with the Space

- The Space holds the same workflow as a UI: manual project steps, Motion Control Tools, Referensi Gerakan presets, Mode Otomatis, Pengaturan AI for Gemini, Claude, Muse, ChatGPT, and OpenAI-compatible providers, server-side QC, and the "dari Kiriman Chat" panel.
- The Space's AI features run through the provider the user picks in Pengaturan AI. Without a key, or when the provider is unreachable, the tool falls back to its built-in inference.
- The file picker inside the Muse app WebView is blocked on the user's phone. The tap reaches the button but the file chooser never opens. Use chat-sent files instead, through the Space's "dari Kiriman Chat" panel, or open Muse in a real browser.
- Video generation is blocked in the sandbox. Never claim a video was generated here. The deliverable is always prompts and captions for the user's own Seedance or Dreamina app.
