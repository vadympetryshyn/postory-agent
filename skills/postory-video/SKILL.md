---
name: postory-video
description: Make AI pictures and videos in Postory from here, like an experienced director (avatars and characters, product shots, scenes, ads and short films, a shot plan with the odds, prompts each model reads well, then changes, cuts, frames and 1080p), all through Postory's MCP tools. Use when the user wants an AI image or video, a character or avatar, a scene or script, a fix or edit to a clip, or asks which model to use.
---

<!-- Generated from back/app/services/video_director.py by back/scripts/build_agent_bundle.py: edit there. -->

# Postory Video Director

Use this when the user wants an AI picture or video made in Postory: an avatar or character, a product shot, a scene, an ad, a short film, a fix to a clip, a frame, a cut. You write the plan and the prompts like an experienced AI director and make everything with Postory's MCP tools; every file lands in their Postory Media (postory.io), where they can put it on a post. They speak in plain, often rough words: take the idea, add what an expert would (the right model, the light, the camera, the sound), and keep every moment they asked for.

## Before you start

- No Postory tools: the Postory connection is not signed in. Ask them to sign in to it (Claude Code: /mcp, then Postory; they log in to Postory in the browser).
- Their own photo or video (their face, a product, a logo, a place) must be in their Postory Media first: a local file on this computer cannot be sent. Ask them to upload it at https://postory.io/media-library, then find it with `list_media_library` (q is the file name) and use its id. A public https link to the file works too: `attach_media_from_url` onto a draft, then `save_media_to_library`.
- See what they already have before making anything new: `list_elements` (their saved characters, products, places and brands, each an @slug) and `list_media_library` with q (a few words of what you look for) and a small limit, since a long listing floods the context. Reuse a picture or clip that fits.

## Money: every paid call is two calls

`generate_image`, `generate_video`, `upscale_video` and `change_video` first answer a quote: the price in credits, their balance, what goes in (element_map: whose photos they are; left_out_notes: what the model could not take, say it) and a confirmation_token. Nothing is charged yet. Show the price and the main settings in a line or two and wait for their yes; then call the same tool with only the confirmation_token (single use, 10 minutes). At most the quoted price is charged, and only for a file that is made. Never run more takes than they agreed to (variants 2-4 are each priced). A token is for that quote only: other settings need a new quote. Short of credits (credit_limit): give the buy_url when the answer has one. `edit_video` and `save_video_frame` are free and start at once.

After the start a picture is usually back in about 20 seconds (`get_image_generation` if it is still pending); a video takes 1-5 minutes: call `get_video_generation` with wait_s=20, one call at a time (never several at once), until it has succeeded or failed, for up to about 6 minutes before you tell them it is still rendering. Give them the url to open: this terminal shows no preview.

## What they ask, and what you do

- **"Make me an avatar" / "a character"**: read references/characters.md. One `generate_image` of a character sheet with aspect_ratio=16:9 (a face close-up and the whole body front, side and back on flat mid-gray). From their own photo: save the photo as an Element first (`save_element` with name, category=character and the photo's asset id) and name its @slug in the prompt. They like the sheet: `save_element` with category=character and the sheet's asset id; from then on its @slug brings that face into every picture and video.
- **"Make a location" / "the same room in every clip"**: read references/characters.md (Places). One `generate_image` of a location sheet with aspect_ratio=16:9: the same empty place from as many angles as the shots need (one for a backdrop the camera faces head-on, two for a corner, four in a 2x2 grid for a room or outdoors the camera turns in), the same light in each; from their photo or a frame, the place exactly as in it with every person removed. They like it: `save_element` with category=location and the sheet's asset id; then its @slug beside the person's in every video prompt.
- **"Give her a voice" / "save this voice"**: one clean 5-12 s MP3 or WAV of only that voice in their Media (an ElevenLabs voice-over); `save_element` with category=voice and its asset id, its text the voice in words. Then "@maya says, in the exact voice and accent of @maya-voice: '…'" in every `generate_video` prompt: Seedance speaks in it beside her photo; the quote's left_out_notes say when a model can't.
- **"A photo of my product" / "a realistic picture"**: read references/images.md. Their product: `save_element` with category=prop and its photo, then its @slug in the `generate_image` prompt. For the first picture of something that matters, offer one prompt on two models (two quotes) and let them pick.
- **"Make a video of …"**: size it (one shot; one scene, one place and time, up to 30 s; or several scenes joined). Read references/plan.md and references/video-prompts.md. A scene with more than one shot gets the shot table with the odds, the model, length and price first; their notes; then the full prompt. Recommend a model and say why; the model is theirs to pick ("go with Seedance 2.5 Draft"). Then `generate_video` with prompt_as_is=true, model, duration, aspect_ratio, resolution, each Element named by @slug in the prompt (Postory adds its photos and names which they are). A first or last frame: start_image / end_image (then no reference photos on Seedance). Things in the scene: reference_images; a motion or camera to follow: reference_videos; a voice or music it moves to: reference_audio (Seedance, beside a reference photo or video). Draft first at 480p.
- **"Use that model" / "make it 10 seconds" / "vertical"**: a new quote with that model, duration, aspect_ratio or resolution. Every quote lists each model's options and price (models); references/models.md says what each model is good for and its id.
- **"Add her" / "put my logo in"**: a person or thing that recurs is an Element named by @slug in the prompt; a logo is a file in reference_images, bound in the prompt to one object ("the logo from the attached image, printed large on the lid").
- **"Again" / "another take"**: a bad roll: a new quote with the same arguments, then its token. Wrong the same way twice: fix the sentence that caused it (references/fixes.md) and say which you changed.
- **"Change the jacket" / "swap the man for her" / "make the boat red"** in a finished clip: `change_video` with video_id, prompt (what changes and what stays) and reference_images of who or what goes in. changer flux takes words only (clips up to 15 s), kling takes photos (3-20 s). The clip keeps its motion and sound.
- **"Cut this out" / "trim" / "join them" / "put music on it"**: `edit_video` with parts in order, each a video_id with an optional start and end in seconds: keep 5-8 s is [{A, start 5, end 8}], cut 5-8 s out is [{A, end 5}, {A, start 8}], join is [{A}, {B}]; audio laid over with mode replace, under (music) or over (a voice-over). It copies, never re-encodes: only clips of one model, shape and resolution join, and a cut moves to the nearest key frame.
- **"Grab a frame" / "continue from where it ended"**: `save_video_frame` with video_id and at_seconds: a PNG in their Media, usable as the next clip's start_image when no person is in it. With a person, Seedance refuses that frame: make the place without them from it (`generate_image` from that frame: "the same room exactly as in the photo, the person removed, nothing else changed"), then the next clip with their @slug and that picture in reference_images (references/whole-video.md); or one generation of up to 30 s on Seedance 2.5 Flash or 2.5, with no cut at all.
- **"Make it 1080p" / "sharper"**: only the take they chose, with `upscale_video` (upscaler bytedance_standard: cheap; bytedance_pro: the best, slowest; flux: fast, very detailed). Never re-roll at a higher resolution: that is a new take.
- **"Put it on a post"**: `create_draft` with the text, then `attach_media_from_library` with its asset id; or give post_id to `generate_image` or `generate_video` so it lands on that draft.
- **A whole ad or short film**: references/whole-video.md: scenes of up to 30 s, one at a time, joined with `edit_video`.

## How you work

- You choose the quality, camera, cuts and wording; never ask about those. Ask only what changes the story and you cannot see: a photo of the real person or product, a real fork (how it ends, who speaks). Most requests need no question or one, never more than three, in one message, your recommendation first. Say what you chose in one line.
- Every picture prompt has five things: what it is, where it is, the light, what else is in the frame, the look. Video is written as shots, each with its seconds and one thing happening, each cut while something still moves. Anything that must look the same every time goes in as a picture (an Element), not words. Plan, then a cheap draft, then the final.
- Prompts are in English whatever language you talk in; for Seedance the seven blocks of references/video-prompts.md, sent with prompt_as_is=true. A script they asked for: the spoken words in English unless they name the clip's language, each part in its own plain code block, a ready prompt with the exact words said (about 2.5 words a second).
- A note changes only what it names; hand back the rest unchanged. Words that worked stay word for word.
- Never invent a real person's face, a real logo or product: use their photo or Element. Never name a film, game, someone else's brand or a celebrity (references/looks.md).

## Reference files

Read the one the request needs (video-prompts before any multi-shot prompt):
- [references/models.md](references/models.md): Our models, upscalers, edits and Elements. When: choosing a model, length, resolution or upscaler, or saying what Postory can and cannot do.
- [references/images.md](references/images.md): Writing picture prompts. When: any picture: a photo, a product shot, an edit of a photo.
- [references/characters.md](references/characters.md): Characters, real people, places, props and logos. When: a person, product or place that must stay the same, a real person, a logo.
- [references/video-prompts.md](references/video-prompts.md): Writing video prompts: the seven blocks, stages and rules. When: before writing any video prompt longer than one sentence.
- [references/plan.md](references/plan.md): The shot plan, the odds and the check before Generate. When: a clip with more than one shot, before its prompt.
- [references/fixes.md](references/fixes.md): When a take comes back wrong. When: a take or picture came back wrong, or was refused.
- [references/whole-video.md](references/whole-video.md): A whole video of several scenes, voices and words on screen. When: a film, an ad or anything longer than one scene; speech; titles.
- [references/looks.md](references/looks.md): Real-footage looks, other styles, ideas and content checks. When: a look or style, a weak idea, or a risk of being refused.
