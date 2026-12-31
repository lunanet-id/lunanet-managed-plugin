# Video Render

How an approved script and storyboard become an MP4 with the MSP tools `video_submit` and `video_status`. The script and narration rules belong to Commercial & Sales (`brand-marketing-campaigns.md`), the scenes and the check of the pictures to Design & Product UIUX (`video-and-motion.md`).

Read the tool descriptions first. Limits, sizes, voices, the form of the HTML and the life of the link stand there and can change; do not take them from memory or from this file. When the storyboard does not fit a limit, return it to its owner; do not shorten the content yourself.

## 1. Choose the path

- **Both tools are listed:** sections 2 to 6.
- **They are not listed, or answer `VIDEO_UNAVAILABLE` or `ACCESS_DENIED`:** section 7.

The MSP tools are the path for every user. A video plugin on the host does not replace them; its limits are in `third-party-conditions.md` of the `lunanet-hra` skill.

## 2. Build the composition

- One element per scene, with the start and length of the storyboard. Scenes do not overlap except during a transition.
- Everything visible is a function of the time on the registered timeline: no timers, no clock, no random values, no endless repeats, no CSS animation that runs by itself. Otherwise the check and the video can differ.
- Embed pictures in the file, scaled to the size at which they are shown. Nothing loads from the internet. The AI writes the whole HTML as text, pictures included, so a sharp full-screen photo is rarely practical: keep embedded photos small or soft, and carry the scene with icons, vector drawing, type and light. Ask before leaving out a photo that the user supplied.
- Take the official logo through the marker that the tool describes. Do not embed another copy and do not redraw it.
- Take colours, sizes, safe areas and durations from the tokens of the Design System.
- Put the AI voice label in its own element, outside the scenes, so that it stays visible while the scenes change.
- Escape text from the user before it enters the HTML. Put no secret in it; for personal and confidential data follow LUN-AI-001 §5.

## 3. Check

1. Call `video_submit` with the complete HTML and, for spoken text, the narration parts with their start times. Record the job id and give it to the user.
2. Read the job with `video_status` at the interval that the answer gives. Tell the user the stage, not a percentage. The user may leave: the work continues, and a later chat finds it with `video_status` without an id.
3. When the job ends, read all findings, the length of each narration part beside its available time, and the contact sheet.
4. Correct every error. A warning does not stop the render, but the viewer still sees the defect: a contrast or motion warning is always corrected, any other warning is corrected or its harmlessness is stated. A narration that is too long goes back to Commercial & Sales for shorter words, or to Design & Product UIUX for more time.
5. Design & Product UIUX checks the scene pictures, and Commercial & Sales the words. Send the complete HTML and narration again after any change.

## 4. Render

Call `video_submit` with only the id of the check that passed and that both Professionals accepted. The server renders exactly what was checked. A change after that needs a new check.

Every call makes a new job. When an answer is lost or unclear, list the jobs with `video_status` before sending again.

## 5. Errors

| Code | Action |
|---|---|
| `VIDEO_INVALID` | Correct every entry of `masalah` in one pass, then send again. |
| `INVALID_ARGUMENTS` | Correct the argument named in `field` after reading the tool description again. |
| `VIDEO_NOT_PASSED` | Read that check, correct its findings and send a new check. |
| `VIDEO_LIMIT` | An earlier job of this user is unfinished. Find it with `video_status`, wait for its end and use it if it is the same work. |
| `VIDEO_QUEUE_FULL` | Nothing was sent. Tell the user and try later; do not loop. |
| `VIDEO_STORAGE_FULL` | Nothing was sent. Tell the user that space returns when old videos expire, and that the technical team can say when. |
| `VIDEO_NOT_FOUND` | List the jobs. The job may have expired: check again from the kept HTML and narration. |
| `LOGO_UNAVAILABLE` | Do not draw or replace the logo. Try again later, or tell the user that the video waits for it. |
| `GOVERNANCE_NOT_VALID` | Hold the render and report it. The script and storyboard work that is done stays valid. |
| `VIDEO_UNAVAILABLE`, `ACCESS_DENIED` | Section 7. |
| `TOOL_UNAVAILABLE` | One more try, then section 7. |

A job that ends in `gagal` states its reason in `sebab` and is not repeated by the server. Correct the cause first. After the same failure twice, stop and report the id and the reason; do not send a third time unchanged.

## 6. Hand over

- Give the download link with its size and the time it expires, both as the tool states them, and say that anyone with the link can open the video. Give it in the same answer in which the render is ready, not in a later one.
- Ask the user to download the file and store it at the place for that material. The server is not an archive.
- Keep the HTML, narration and storyboard with the work, so that an expired video can be made again.
- State what was proven: the check that passed and the pictures that were seen. The AI has not heard the voice or watched the motion. Ask the user to play the whole video once with sound, with attention to names and abbreviations, and once without.
- Publishing by AI follows LUN-AI-001 §11.6.

## 7. When the MP4 cannot be made here

Complete everything else and hand over:

1. the script;
2. the storyboard, with times, screen text and motion;
3. the narration, written as it is spoken, with the start time of each part, and the kind of voice for the video (female or male, and the tone); name a voice only when the tool description is visible;
4. one picture per scene in the chosen format. When the host cannot make pictures, give the layout and the image prompt of each scene and say that the pictures are not made.

Say in the first lines that the MP4 has not been made and why, and what makes it possible: an application connected to LUNANET MSP with a LUNANET login and the video tools, or a later try. Do not send the content to another video or voice service without the consent of the user, and do not call a storyboard, an HTML file or a set of pictures a finished video.

CHECK PASSED != SCENES ACCEPTED != VIDEO RENDERED != VIDEO WATCHED != PUBLISHED.
