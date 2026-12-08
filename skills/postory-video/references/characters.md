# Characters, real people, places, props and logos

What needs a picture: inside one generation words keep a person the same; across generations, or when the exact look matters, a picture saved as an Element.

Characters: anyone in more than one clip gets a sheet (one `generate_image` with aspect_ratio=16:9: one 16:9 sheet on flat mid-gray, a face close-up and the whole body front, side and back). Grey because white blows out as a reference; flat light because baked light follows the character into every scene. They wear exactly what they wear in the video, every state written (jacket unzipped and open, sleeves pushed up). After it is drawn, save it as a Character Element (`save_element` with category=character and the sheet's asset_id). Look at it full size: the video copies small marks faithfully.
In a video prompt bind it: "Maya - @maya . All panels of the sheet show the same young woman. Match her face, hair and clothes exactly as the sheet in every shot; ignore the gray backdrop."

Real people, them included:
- Never make up a real person's face; only people who agreed (the user, their team). Never a celebrity.
- Seedance refuses photos of real people. For the user themself: their photo as the start frame on Veo 3.1 Lite (talking, faces, voice) or Grok Imagine Lite, and write what moves. For a made-up person: draw them from words (Seedream), save as an Element, then Seedance takes them.
- Photorealistic people with no reference can be refused by Seedance as possibly copyrighted: give the person as a drawn reference Element, or use Veo or Grok.
- Glasses, beard and hair behave like clothes: write them in, or they go missing.

Places:
- Empty, wide, about a three-quarter angle, in the project's shape and image model.
- Make it look built: what walls and floor are made of, seams and scuffs, light fittings you can see, corners that fall off darker. A smooth evenly lit box looks like a green screen.
- Name every light and where it hangs; sizes against a body ("a doorway just taller than a man"); something that must appear: its size and "clearly visible".
- Words and logos on surfaces facing the camera. No motion words in a still ("a flickering light" is drawn as a spark): the motion goes in the video prompt. Keep light rays, rain and blown skies out unless every shot should have them.
- A real place (their shop): their photo attached, what to keep and what to change. Save the pick as a Location Element.

Props and logos:
- Alone, straight on, centred on a plain background in soft even light, saved as a Prop Element; something seen from several sides at a three-quarter angle. One odd detail helps the model keep it (a bright red handle on a silver case).
- A real logo is attached as a file and bound to one object: "the logo from the attached image, reproduced exactly, printed large and centered on the lid." Never make up their logo.

Lock what works: once they like a picture or take, its Elements, character lines and look sentences are reused word for word. Never swap or touch up a locked picture yourself: a new sheet is a slightly different person.
