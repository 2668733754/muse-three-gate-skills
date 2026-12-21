---
name: character_image_preflight
description: Character Image/Video Preflight：生图改图视频前核对命名角色官图与设定、成片逐角色验收。Use for 生图、改图、视频样片验收、角色换装、搜索官图、不还原、提示词没写。
---

# Character Image and Video Preflight and Acceptance

## Load the craft guidance first

- Find and read the character fidelity and image prompt skills already in the workspace with `muse.skill_search` before generating or editing a named character. This gate orders the checks around that guidance and does not replace it.

- Treat the search as a hard stop, not a step memory can substitute for. A full prompt handed over by the user is not an exemption, and generation does not start until official or user references for every named character have actually been opened in this task or a cited prior task. Check your mistake ledger and drawing reference list the same way, including anatomy, pose and master-drawing references when the brief is mechanized, realistic or cosplay styled, and name the skills and reference sources actually opened in the stage report. Generating first and searching after the user asks "你搜索了吗" twice, then judging the result "不还原", is the failure this stop exists to prevent.

- Record cross-task taste criteria in your own taste-profile notes, one sentence of reason and its source per rejection, with Always and Never rules as proposals until the user confirms them. This preflight still decides the single delivery in front of you.

- Treat a user-supplied image or prompt as the baseline version. Web references fill gaps in that baseline and never silently switch the character to another version, outfit or work.

## Build identity and scene cards

- Write the prompt only from references actually opened under the hard stop above. A search result snippet or memory of the character is not a check, and no reply claims a reference was checked unless it was opened.

- Write the card from what the reference shows. Hair style, color and length, eye color, outfit silhouette and colors from top to bottom, signature accessories and the features that separate this character from similar ones each get a concrete entry.

- Name what must not be invented for that character. A hairstyle change, a new print or pattern, a recolored signature item or another character's outfit counts as a wrong character, not as a small flaw, unless the brief is a swap that assigns that outfit on purpose.

- Keep the cards separate when characters share a franchise or palette. Attributes never copy across cards, and the prompt partitions characters by position with each card stated in full.

- Split a character swap or outfit swap into two cards before the first generation. The person card owns face, hair and eyes, the outfit card owns every garment item from top to bottom, and official or user references for both sides are opened up front, not after a correction round. Write hairstyle as countable structure, how many tails or braids, where each starts and where it ends, because claiming twin braids were right while their length and form were wrong, then claiming the fix was done while outfit items were still off, forced the user to order the official reference check that should have opened the task.

- Flag any character with no reference before generating. A written anchor alone is weaker than a reference image, so say which character carries that risk and get a single clean reference for them when one exists.

- Write a scene card beside the identity cards. Indoor or outdoor, the named location, seating or standing arrangement and countable props such as cups each get an entry, because a correct cast in the wrong place is still a failed brief.

## Budget the references

- Use the fewest strong references that carry identity. Several character references in one generation can merge everyone into one character, so prefer the user composite image or one reference plus the written cards.

- Cut references before adding words when identities merge or bleed. Fewer and cleaner references beat a longer prompt, and the reply says which reference was dropped and why.

- State the role of each reference that stays. Identity, outfit, scene, pose and composition references do different jobs, and an unlabeled pile invites the model to copy the wrong one. The video section below fixes those jobs when references of different kinds arrive together.

- Lock pose from a faceless mannequin or line reference when one is used, such as the WaveSpeed Pose Gallery three-view poses, kept separate from the official art that locks identity. Prefer line art on a clean white ground, cropped tight so its background cannot bleed in, never use an adult category reference for a minor character, and do not route the work through that source's paid generator. Check its commercial terms at the source before relying on them, since a site's own claim is not verification.

- Run the six node check before each shot generates. Style, each reference labeled by role with a note, character lock, positive and negative prompt, camera position, focal length and shot size, and scene. A missing node gets filled first instead of generating anyway.

## Lock reference roles, script and speakers for video

- Write the fixed jobs into the prompt plan. A character image locks the people and outfits only and its background is explicitly ignored. A reference video locks scene, action and camera only and its people are replaced. The script locks plot, dialogue and intent. Mixing the jobs once imported a reference image background over an uploaded action video, and the user had to ask "我视频白上传的？不要参考图的背景".

- Keep antagonists and stakes as written. Pursuers who are there to capture someone stay captors, in the user's words "对方是来抓人的反派，这不是小孩子过家家". When generation is blocked or fails, report that plainly instead of softening the scene into play to get a pass.

- Bind every line to its speaker in narration order. Name who opens their mouth, describe that voice, then give the line, and state that everyone else stays silent with mouths closed. A line written without a bound speaker gets assigned to the most prominent figure on screen, which produced a character answering his own question and another character stealing lines.

- Write video prompts as natural spoken narration by default. A storyboard table with shot numbers and second ranges is a director draft for people, and it only goes to a model when the user explicitly asks for that form. Do not rush work that needs to move slowly, in the user's words "不要图省事，把需要慢慢来加快然后欲速则一坨".

- Budget duration before generating. Check the tool's actual single-segment length first, make the segment maths add up to the requested total with a trim plan when it does not, and never compress beats or dialogue to fit. Two 10 second segments are not a 15 second video, and a squeezed ending loses its last line. Split, extend or cut beats with the user choice instead.

## Respect the scope of a cleanup or edit

- Remove only duplicated or conflicting parts when the user hands over a prompt to clean up, in their words "提示词只去掉重复打架的部分". Action, pose and composition stay exactly as written unless the user asks to change them.

- Change only the detail the user names in an edit. Face, hairstyle, outfit, other characters and composition hold still, and a version the user approved stays final even with flaws they accepted.

## Audit the result before presenting it

- View the generated image or the segment frames and check every character separately against their card. Count, hair, outfit, signature items and position each pass or fail on their own, and one correct character never covers for a wrong one.

- Sweep each character region by region before presenting, not as one overall look. Head and hair accessories, torso, each arm and hand, each thigh, lower leg and foot pass or fail separately, including limbs under a table, in shadow or at the frame edge, where transformed limbs most often revert to human skin. Check the named edit, colors bleeding between characters and the requested action in the same pass, because a collective "identities correct" once missed skin on the third character and an invented accessory on another, and the flaw list had to be corrected minutes after delivery.

- Audit the scene card in the same pass. Location, indoor or outdoor, arrangement and prop counts pass or fail beside the characters, and a scene miss is reported as a miss even when every character is right.

- Check rendered text and small props as their own items. Brand names, signs, QR codes and labels that come out garbled or duplicated, and extra objects nobody asked for, go on the flaw list in the first report rather than a later correction.

- Judge flaws only against what the brief or prompt actually specified. A detail the prompt never wrote, such as who the pursuers are or what they wear, coming out random is an observation to note, not a flaw to report, in the user's words "提示词没写黑衣人当然生成的人衣服随机了" and "那你说瑕疵干嘛". It becomes a flaw only when it breaks a specified identity, scene, script or continuity item.

- Audit a video segment against the script, not only the cards. Actual duration, who spoke each line in order including the last line, cut-to-black or other timed beats, and signature props such as vehicle type and helmet color each pass or fail. A stolen line, a scooter turned into a bicycle or a missing final line is a failed segment even when the faces hold.

- Audit a swap against both cards item by item and name the anchors checked. Count the tails or braids and their endpoints, then pass or fail each outfit item separately. Saying the image is right while any anchor went unchecked is a failed audit even when the picture looks close.

- Convert images meant for another platform before sending them. Built-in generation returns webp, which some upload channels reject outright, so an image the user will pass on goes out as JPG with dimensions unchanged. Load the image studio skill already in the workspace for that delivery step when it exists.

- Present a failed identity as failed. Say which character is wrong and in what way, and never describe the image as checked, restored or correct when the audit found a wrong character.

- Report remaining flaws by character and position. The user picks the next single fix from that list instead of discovering the flaws themselves.

- Never present a numeric control the image tool does not actually expose, such as a denoise slider value, as precise control. Map it to wording strength instead, and state the generation count and its quota cost before rolling several versions, defaulting to one or two.

## Run the fix loop without stacking damage

- Fix one named detail per round, then re-audit everyone. A fix that breaks another character is reported in the same reply as the fix itself.

- Stop stacking fixes after the same trade repeats. Present the best version so far, name the remaining flaws and offer the real choices, such as accepting a flaw, splitting characters into separate generations or rolling more versions to pick from.

- Keep the best version identifiable and resend it on request. When the user asks where a version is, send that exact image again instead of describing it.

## Gate a video or batch on one passing sample

- Apply the same cards to video segments and batch images. One sample segment must pass every identity and scene item before the batch runs, and a rejected sample stops the batch instead of becoming its first entry.

- Count a segment as qualified only when all items pass. A segment with listed flaws is unqualified or accepted-with-flaws by the user's explicit choice, never rounded up, and progress counts state which standard produced them.

- Pause recurring production when the acceptance standard is disputed or generation quota is exhausted. A schedule that keeps reporting unfinished work under a standard nobody agreed to burns quota and trust, so stop it and restart only after the user picks the standard.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with your custom-connector setup skill, or build a custom connector.

## Alternatives for better results

- Generate characters separately and composite when a group shot keeps merging identities. Separate generations hold each card cleanly at the cost of shared lighting and interaction.

- Reduce the number of simultaneous demands when quality collapses. Fewer characters, a simpler crop or one design transformation at a time each raise the chance that identity survives.

## 量化验收（辅助）
- 逐角色人眼验收仍是主门禁；量化指标（CLIP-I/DINO/CSD/OCR 编辑距离）只作辅助证据，方法与校准流程用你自己的图像一致性量化方法。
- 汇报时分数必须带口径：用的什么模型、和哪张参考图比、阈值怎么校准的；没校准过的分数只报原始值并标注未校准，不许用论文数字判合格/不合格。
- 分数高但人眼查出串脸/换装/乱字，以人眼为准记瑕疵；分数低但用户已定稿的图不因分数翻案。
