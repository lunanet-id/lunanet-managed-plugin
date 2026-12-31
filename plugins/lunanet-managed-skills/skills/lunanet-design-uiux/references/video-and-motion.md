# Video and Motion

From an approved script to scenes that can be rendered. Who leads and who joins is in the company vault note `kn-org-alur-kerja-desain`, section "Video dan motion". Values for formats, safe areas, text sizes, durations, transitions and motion safety are in `video-motion.md` and `tokens.json` of the LUNANET Design System: read both before the storyboard.

| Part | Where |
|---|---|
| Script, opening, call to action, narration, AI voice conditions | `lunanet-commercial-sales`, `references/brand-marketing-campaigns.md` |
| Storyboard, screen text, motion intent, check of the pictures | this file |
| Check, render, error codes, download link, host without the video tools | `lunanet-technical-engineering`, `references/video-render.md` |

## 1. Start from the script

Start when these are known: the goal, the viewer, the channel, the length and the script. Take the format from the channel. When the channel is unknown, choose the usual format for the medium and name it at delivery.

Mark in the script each point where the viewer must understand something new. Each mark becomes one scene.

## 2. Storyboard

One row per scene:

| Field | Content |
|---|---|
| Time | start and length in seconds |
| Message | the one thing the viewer knows after this scene, in one sentence |
| Picture | the main picture and where the eye goes first |
| Screen text | the exact words |
| Narration | the sentence that is spoken, or none |
| Motion | what moves, why, and the transition to the next scene |

- One message per scene. A second message becomes a second scene or is dropped.
- The first scene shows the subject or the viewer's problem at once. A logo alone is not an opening.
- Proof such as a service level stands in its own scene, with its scope words.
- The last scene holds one call to action, the contact and the logo, long enough to read and act on.
- Screen text and narration say the same thing. The screen carries the key words, not the full spoken sentence.
- Scenes differ in composition while light, type and colour stay one family. A row of identical title cards is a slide deck, not a video.

Show the storyboard to the user before the scenes are built, unless the user asked for the finished video.

## 3. Reading time

- Count the characters of all text that must be read in the scene, spaces included.
- Reading time in seconds = characters ÷ 13. Never go faster than characters ÷ 17. Both are published reading speeds for Indonesian subtitles: 13 for children's programmes, 17 for adults. The slower one leaves time for the picture.
- Count from the moment the text stands still. Add the time it needs to move in and out.
- The scene lasts as long as the longest of its reading time and its narration. If the total is too long, cut words before cutting time.

## 4. Motion with a purpose

Give each movement one reason: lead the eye, show order or a relation, or change the scene. Remove a movement without one.

- Text and proof are complete and still by the middle of the scene. The contact sheet shows scenes at one moment, and a viewer who looks up late must still understand them.
- Bring items in one by one only when their order matters.
- A connecting line, an arrow or a growing bar shows a real relation or a real value.
- Motion safety is part of the design, not a setting: the finished file cannot follow the reduced-motion setting of the viewer.

## 5. Understood without sound

Cover the narration and read only the pictures and screen text. The viewer must still know the offer or subject, the proof and the next step. If not, move the missing words to the screen. This also serves viewers who are deaf or hard of hearing.

The label for the AI voice is a separate text element inside the safe area, at the size and contrast of the Design System, and does not cover other content. Its wording and the time it must stay visible are in the narration rules.

## 6. Check the pictures before the final render

Look at the picture of every scene at full size, not only at the text of the findings. For each scene:

1. The message is clear in one look, with one focal point.
2. Words, numbers, names and contacts equal the script.
3. Text, logo, label and call to action are inside the safe area and at or above the minimum size.
4. Contrast holds against the part of the background that is really behind the text.
5. The logo is the official file, whole and with clear space. The file has empty space at its edges: align the visible letters, not the edge of the file, with the text.
6. Nothing overlaps, is cut off or is still half in.
7. Depth, light and picture quality match the visual language of the Design System.

Then read the timeline for what a still picture cannot show: reading time, order, transitions, and light and dark changes that follow each other quickly.

A finding about contrast or motion is corrected also when the tool reports it only as a warning and lets the check pass. After any change, check again; the final render follows a check with no open finding. Scenes that are missing from the contact sheet are checked in a separate picture or reported as not seen.

Still pictures do not prove smooth motion or the match of sound and picture. Name these as open until a person has watched the video.

STORYBOARD APPROVED != SCENES CHECKED != VIDEO WATCHED.
