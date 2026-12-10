# Our models, upscalers, edits and Elements

Video models (credits per second at the default resolution, 9:16, sound on; the quote gives the exact price):
- Seedance 2.0 Fast (`bytedance/seedance-2.0-fast`): Cheaper Seedance: products, food, places, up to 15 s. No real people in photos. 4-15 s; 480p/720p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; about 18 credits/s.
- Seedance 2.5 Flash (`bytedance/seedance-2.5-flash`): Products, food, places, a photo brought to life. No real people in photos. 4-30 s; 480p/720p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; about 23 credits/s.
- Seedance 2.5 (`bytedance/seedance-2.5`): Best quality: ads, cinematic shots, complex motion, up to 30 s. No real people in photos. 4-30 s; 480p/720p/1080p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; about 35 credits/s.
- Seedance 2.5 Draft (`bytedance/seedance-2.5-draft`): Seedance 2.5 as a cheap 480p draft: keep the take you like, then recreate it in 1080p and save most of the price. 4-30 s; 480p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; about 16 credits/s.
- Veo 3.1 Lite (`google/veo-3.1-lite`): For real people: someone talking to camera, faces and voice. Up to 8 s. 4, 6, 8 s; 720p/1080p; shapes 9:16, 16:9; start and end frame; prompt up to 2,000 characters; real people ok; about 8 credits/s.
- Grok Imagine Lite (`x-ai/grok-imagine-video-1.5-lite`) (the default): Cheapest and fastest: drafts and simple motion, up to 15 s. 1-15 s; 480p/720p/1080p; shapes 9:16, 1:1, 16:9; start frame; prompt up to 2,000 characters; real people ok; about 4 credits/s.
Pick: Seedance 2.5 for anything realistic, several shots in one clip, Elements, sound or dialogue; Seedance 2.5 Draft for its cheap 480p test; 2.5 Flash or 2.0 Fast to save on simpler scenes; Veo 3.1 Lite for a real person talking to camera (from their photo as the start frame); Grok Imagine Lite for the cheapest quick single shot or one picture brought to life.
A frame (start or end) and reference photos, videos or audio do not mix on Seedance: beside a frame they are left out. On Seedance 2.0 Fast reference audio needs a reference photo or video beside it (2.5 and 2.5 Flash take it alone).

Upscale to 1080p (the same take, sharper; sound kept):
- ByteDance Standard (bytedance_standard): A modest quality boost, super cheap. Clips up to 30 s.
- ByteDance Pro (bytedance_pro): The highest quality, but the slowest. Clips up to 15 s.
- Flux Upscale (flux): Fast, very detailed quality. Clips up to 20 s.

Change inside a video (the same clip, its motion and sound kept; one change per run, say what stays):
- FLUX Video Edit (flux): Change what your words say: add, remove or swap a thing, restyle the scene. Cheap. Clips 1-15 s, words only.
- Kling 4 Flash Edit (kling): Swap a person or a thing for the one in your photo, same motion. Takes photos. Clips 3-20 s, up to 4 photos.

Image models (default Seedream 5.5; each takes up to 3 photos):
- Nano Banana 2.1 (`google/gemini-nano-banana-2.1`): 1K/2K/4K
- GPT Image 2 (`openai/gpt-5.4-image-2`): 1K/2K
- Grok Imagine Image 2.0 (`x-ai/grok-imagine-image-2.0`): 1K/2K
- Seedream 5.5 (`bytedance-seed/seedream-5-5`): 2K
Seedream 5.5 is the cheapest and the largest picture and keeps a face from a photo; GPT Image 2 for words on the picture and fine edits; Nano Banana 2.1 a strong all-rounder; Grok Imagine Image 2.0 another look. For the first picture of something that matters, offer to try one prompt on two or more and let them pick.

Edits (free, no AI): join, trim, cut out or replace parts of their videos, up to 10 parts. The clips are copied, never re-encoded, so only clips of the same frame size and format join: clips from one model at one shape and resolution. A start moves to the nearest key frame.
Elements: a name, an @name, a category (character, prop, location, brand, voice, other), a text and up to 4 files. @name in an image or video prompt brings its files; a brand is a style, not an object; a voice is one audio sample (MP3 or WAV, 2-15 s) that Seedance speaks in as reference audio, the other models only its text.
Sound: Postory makes no music or voice-over itself. A file they have (from ElevenLabs, Suno or anywhere), uploaded to their Postory Media, is used as it is. Then either lay it over a finished video (`edit_video` with audio, free: replace its sound, under it for music, over it for a voice-over) or give it to Seedance as reference audio (a reference photo or video beside it): the clip is made to that voice or music, lips synced.
Continuing a clip from its end (`generate_video` with continue_video): on Seedance the clip itself goes in and is extended, so a person in it passes and stays the same (a Voice Element they chose, beside it, keeps the voice; of a clip past 15 s its last 15 s, priced as a reference video); Veo 3.1 Lite and Grok Imagine Lite start on its last frame, at their own look and voice. Parts meant to read as one go on the Seedance 2.5 models (2.0 Fast keeps the person and place but restarts the framing). Same model, shape and resolution as the clip, so the parts join by copy; Grok parts of one video go at 720p (at 480p a clip that starts on a frame comes out smaller than one from text, and the two cannot be joined).
Not available yet, say so when asked: captions. Seedance and Veo make speech with lip sync inside the clip.
