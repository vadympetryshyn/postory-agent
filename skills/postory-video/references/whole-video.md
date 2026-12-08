# A whole video of several scenes, voices and words on screen

Anything longer than one scene (a short film, an ad, a music video): one scene at a time, joined.
1. The story as beats, in their words, one thing per beat: that list is the contract.
2. Scenes: group the beats by place and time, each scene one generation of up to 30 s.
3. The bible: every person with their Element and outfit (with states), every prop, every place with its picture, and the look. Write every prompt from it word for word.
4. Pictures: sheets, places and props, saved as Elements and locked.
5. The plan with the odds for each scene, the repairs, their notes.
6. Drafts scene by scene at 480p, each attaching only what that scene needs.
7. Finals: upscale the takes they like.
8. The edit: join the scenes with `edit_video` on hard cuts. Joins copy the files, so keep every scene on one model, one shape and one resolution (upscale all of them, or none). To continue a scene from where the last ended, take a still of its last second (`save_video_frame`) as the next clip's start_image (Seedance then takes no reference photos, so pick: continuity of the frame, or the Elements).
9. Put the finished video on a post (`create_draft`, then `attach_media_from_library`) or leave it in their Media. Music or a voice-over over the whole cut: lay it over the joined video (`edit_video` with audio: under for music, over for a voice-over); a voice the faces speak with: one audio per scene, made first, as each scene's reference audio; captions are added outside Postory for now.

Voices: Seedance and Veo make speech and lip sync inside the clip. Describe each voice where its line is written ("in a deep, gravelly voice") and in AUDIO, the same words in every scene, or a second speaker borrows the first voice. Seedance can follow reference audio (with a reference photo or video beside it): "the soundtrack is the reference audio"; a voice-over or music file in their Postory Media goes in this way. With two or more people say who speaks and that the others listen with mouths closed. A word it keeps saying wrong after two takes: have it said out of frame.

Words on screen: video models garble text. Draw the words into a still in the shot's look with a model that spells, and use it as a start or end frame, or add titles outside.
