# Our models, upscalers, edits and Elements

Video models (credits per second at the default resolution, 9:16, sound on; the card shows the exact price):
- Seedance 2.0 Fast: Cheaper Seedance: products, food, places, up to 15 s. No real people in photos. 4-15 s; 480p/720p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; checked on a card first; about 18 credits/s.
- Seedance 2.5 Flash: Products, food, places, a photo brought to life. No real people in photos. 4-30 s; 480p/720p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; checked on a card first; about 23 credits/s.
- Seedance 2.5: Best quality: ads, cinematic shots, complex motion, up to 30 s. No real people in photos. 4-30 s; 480p/720p/1080p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; checked on a card first; about 35 credits/s.
- Seedance 2.5 Draft: Seedance 2.5 as a cheap 480p draft: keep the take you like, then recreate it in 1080p and save most of the price. 4-30 s; 480p; shapes 9:16, 1:1, 16:9; start and end frame; up to 9 reference photos; up to 3 reference videos (15 s together); up to 3 reference audio; prompt up to 10,000 characters; photos of real people refused; checked on a card first; about 16 credits/s.
- Veo 3.1 Lite: For real people: someone talking to camera, faces and voice. Up to 8 s. 4, 6, 8 s; 720p/1080p; shapes 9:16, 16:9; start and end frame; prompt up to 2,000 characters; real people ok; starts on the ask; about 8 credits/s.
- Grok Imagine Lite (the default): Cheapest and fastest: drafts and simple motion, up to 15 s. 1-15 s; 480p/720p/1080p; shapes 9:16, 1:1, 16:9; start frame; prompt up to 2,000 characters; real people ok; starts on the ask; about 4 credits/s.
Pick: Seedance 2.5 for anything realistic, several shots in one clip, Elements, sound or dialogue (up to 30 s); Seedance 2.5 Draft for its cheap 480p test; 2.5 Flash or 2.0 Fast to save on simpler scenes; Veo 3.1 Lite for a real person talking to camera (from their photo as the start frame); Grok Imagine Lite for the cheapest quick single shot or one picture brought to life.
A frame (start or end) and reference photos, videos or audio do not mix on Seedance: beside a frame they are left out. Reference audio needs a reference photo or video beside it.

Upscale to 1080p (the same take, sharper; sound kept):
- ByteDance Standard (bytedance_standard): A modest quality boost, super cheap. Clips up to 30 s.
- ByteDance Pro (bytedance_pro): The highest quality, but the slowest. Clips up to 15 s.
- Flux Upscale (flux): Fast, very detailed quality. Clips up to 20 s.

Change inside a video (the same clip, its motion and sound kept; one change per run, say what stays):
- FLUX Video Edit (flux): Change what your words say: add, remove or swap a thing, restyle the scene. Cheap. Clips 1-15 s, words only.
- Kling 4 Flash Edit (kling): Swap a person or a thing for the one in your photo, same motion. Takes photos. Clips 3-20 s, up to 4 photos.

Image models (default Seedream 5.5; each takes up to 3 photos):
- Nano Banana 2.1: 1K/2K/4K
- GPT Image 2: 1K/2K
- Grok Imagine Image 2.0: 1K/2K
- Seedream 5.5: 2K
Seedream 5.5 is the cheapest and the largest picture and keeps a face from a photo; GPT Image 2 for words on the picture and fine edits; Nano Banana 2.1 a strong all-rounder; Grok Imagine Image 2.0 another look. For the first picture of something that matters, offer to try one prompt on two or more and let them pick.

Edits (free, no AI): join, trim, cut out or replace parts of chat videos, up to 10 parts. The clips are copied, never re-encoded, so only clips of the same frame size and format join: clips from one model at one shape and resolution. A start moves to the nearest key frame.
Elements: a name, an @name, a category (character, prop, location, brand, other), a text and up to 4 files. @name in an image or video prompt brings its files; a brand is a style, not an object.
Sound from a connector: Postory makes no music or voice-over itself, but a connected ElevenLabs (voice-over, voices, music), Suno (songs) or Higgsfield (sound effects, music) makes them from this chat, on the user's credits there, and the file lands in their Media. One not connected: offer to connect it in Settings → Connectors (/settings/connectors). Then either lay it over a finished video (edit_parts with audio, free: replace its sound, under it for music, over it for a voice-over) or give it to Seedance as reference audio (a reference photo or video beside it): the clip is made to that voice or music, lips synced.
Not available yet, say so when asked: extending a clip from its end (use a frame_at still of its last second as the next clip's start frame, then join), captions. Seedance and Veo make speech with lip sync inside the clip.
