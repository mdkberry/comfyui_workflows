using fl2va or ref int8 pruned models with the two images provided in this folder as image 1 and image 2 and setting duration to 5 seconds, 21:9 ar or 16:9 both tested all results caused the stutter for me unless the lora mentioned was used with fl2va model.

here are some example prompts if you want to try it:

## PROMPT 1

subject_definitions:
<Picture 1> is the first frame of [Shot 1], a high, wide-angle aerial view looking forward and downward over a vast, unbroken carpet of dark green, pointed pine crowns with a fine, even texture, stretching to a slightly curved horizon under a pale grey-white overcast sky with a soft haze line along the horizon.
<Picture 2> is the last frame of [Shot 1], a high, wide-angle aerial view looking forward and downward over a vast pine forest in soft overcast daylight. A large green meadow clearing sits in the middle distance, ringed by dense pointed pine crowns, with a stand of pale green birch trees on its right side, a few dark horses grazing on the grass, and a thin trail of campfire smoke rising near the centre of the clearing. A narrow dirt track runs up the centre of the frame from the bottom edge, between two walls of pine crowns, and leads straight into the clearing. The horizon is slightly curved under a pale grey-white sky.
<Subject 1> is the pine forest: an unbroken canopy of dark green, pointed pine crowns in soft overcast light, as in <Picture 1> and <Picture 2>.
<Subject 2> is the meadow clearing in <Picture 2>, with its grazing dark horses, birch stand, and thin campfire smoke. It is a calm, still scene and its contents stay exactly as they are.

summary:
[keyframe completion] The target video is a single continuous bird's-eye flight with no cuts, no dissolves, and no transitions. It starts on <Picture 1>, carries on gliding forward over the dense green pine canopy, drops gradually lower and tilts forward and downward as the clearing in the distance grows, and arrives at the framing of <Picture 2>, with the dirt track leading into the clearing.

retention_analysis:
<Picture 1> ([Shot 1] first frame): fully_preserved - the video opens on this exact high, wide view of the uniform pine canopy.
<Picture 2> ([Shot 1] last frame): fully_preserved - the final frame matches this forward-and-downward view of the clearing, the track, and the surrounding pines, reached in the same continuous motion.
<Subject 1> (appears in [Shot 1]): fully_preserved - the same green pine forest throughout, with no change of light or colour.
<Subject 2> (appears in [Shot 1]): fully_preserved - it starts as a small clearing in the middle distance and grows steadily as the camera approaches, keeping the same shape, horses, birch stand, and smoke.

detailed_description:
The target video is in a realistic, cinematic nature-documentary style, shot as one unbroken take, in full colour, with a wide-angle lens and soft, flat overcast daylight.
[Shot 1] The shot begins from <Picture 1>: a high aerial view over <Subject 1>, an unbroken canopy of dark green, pointed pine crowns stretching to a slightly curved horizon under a pale grey-white overcast sky. The camera glides forward in one continuous, fluid take, like a crow riding a steady current of air, at a constant, fast, even speed from the first frame to the last. It flies over the same pine forest the whole way, and the crowns stream past below with no cut, no dissolve, and no change of place. Far ahead in the middle distance, a small green clearing, <Subject 2>, shows among the pines and grows steadily as the camera flies toward it. The camera drifts gradually lower and tilts forward and downward, so the pointed crowns grow larger and the clearing opens up ahead of it. As the camera nears, a narrow dirt track appears between two walls of pines at the bottom centre of the frame, and the camera follows its line, flying straight along it toward the clearing. Within the clearing, dark horses graze calmly, a stand of pale birch trees stands on the right, and a thin trail of campfire smoke rises near the centre. All of it stays still and unchanged. The camera arrives at the wide-angle, forward-and-downward view of <Picture 2>, with the pine walls on both sides, the track leading into the clearing, and the curved horizon above. It is still flying forward at the same speed in the final frame.

overall_soundscape:
Strong, steady wind rushing past the camera at a constant level, with a faint, continuous rustle of the pine canopy.

non_diegetic_music:
N/A

---

## PROMPT 2

subject_definitions:
<Picture 1> is the exact first frame of [Shot 1].
<Picture 2> is the exact last frame of [Shot 1].

<Subject 1> is the dense pine forest, characterised by dark green, pointed pine crowns and a continuous, finely textured canopy under soft overcast daylight. Its appearance is established by both <Picture 1> and <Picture 2>.

<Subject 2> is the meadow clearing visible in <Picture 2>, including its grazing horses, pale green birch trees and thin campfire smoke.

detailed_description:
[Shot 1] The shot begins from <Picture 1>, looking forward over <Subject 1>.
Far ahead, <Subject 2> gradually becomes visible between the pine trees.
The camera approaches <Subject 2> and arrives at the exact composition of <Picture 2>.

overall_soundscape:
Strong, steady wind rushing past the camera at a constant level, with a faint, continuous rustle of the pine canopy.

non_diegetic_music:
N/A

---

### PROMPT 3

How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot 1) aligns with the 8.00-second mark of the target video.

integrated_multimodal_description: [Shot 1] Realistic, cinematic nature-documentary style, in full colour, with a wide-angle lens and soft, flat overcast daylight, a single continuous bird's-eye flight filmed as one unbroken take with no cuts, no dissolves, and no transitions. The shot begins in the position and framing of Picture 1: a high aerial view looking forward and downward over a vast, unbroken carpet of dark green, pointed pine crowns with a fine, even texture, stretching to a slightly curved horizon with a soft haze line under a pale grey-white overcast sky. The camera is already moving in the first frame. It pushes in with large amplitude at fast speed, gliding forward in one continuous, fluid motion, like a crow riding a steady current of air, at a constant, even speed from the first frame to the last. It flies over the same pine forest the whole way, and the crowns stream past below with no change of place, light, or colour. Far ahead in the middle distance, a small green meadow clearing comes into view among the pines and grows steadily as the camera flies toward it, keeping the same shape, grazing dark horses, stand of pale green birch trees, and thin campfire smoke as in Picture 2. The camera drifts gradually lower and tilts forward and downward, so the pointed crowns grow larger and the clearing opens up ahead. As the camera nears, a narrow dirt track appears between two walls of pine crowns at the bottom centre of the frame, and the camera follows its line, flying straight along it toward the clearing. Within the clearing, the dark horses graze calmly on the grass, the birch stand sits on the right side, and the thin trail of campfire smoke rises near the centre. It is a calm, still scene, and its contents stay exactly as they are. The view converges on the exact composition of Picture 2: a high, wide-angle view looking forward and downward, with the pine walls on both sides, the dirt track running up the centre from the bottom edge and leading straight into the clearing, and the slightly curved horizon above. The camera reaches this framing in the same continuous motion and is still flying forward at the same speed in the final frame.

overall_soundscape: Strong, steady wind rushes past the camera at a constant level, with a faint, continuous rustle of the pine canopy.

non_diegetic_music: N/A

---

### PROMPT 4

