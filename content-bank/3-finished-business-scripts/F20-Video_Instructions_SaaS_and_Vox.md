# Video_Instructions_SaaS_and_Vox.docx


Source file: `Downloads/Video_Instructions_SaaS_and_Vox.docx`

#### Video instructions: SaaS (Karma) and Vox (8x.business)

Compiled 7 Dec 2026 from your own approved reels, feedback rules and project notes. Source files: Videos/MotionSmith/KARMA_REEL_DNA.md, karma-saas-launch/TASTE.md, ~/.claude/skills/vox-explainer-reel/SKILL.md, EGC Echo + LinkedIn 5 Posts decisions.

MotionSmith content (engine instructions, saas-launch style guide, taste frames) is NOT copied here: MotionSmith does not allow saving its guides to disk. Pull them fresh each chat: start_project, then get_style("saas-launch") (main look: taste frame s051, sub-look bright-flat / two-world).

#### 0. Rules for every brand

- Script order: stakes line (what viewer wins if they know / loses if they don't, urgency + FOMO, aimed at "you") -> super hook -> body -> CTA.

- Every script delivered with inline ElevenLabs [emotion] tags per line ([confident], [dry], [beat] ...).

- Never change the user's script words once given.

- Anti-AI copywriting rules (30 rules) on every caption and on-screen line.

- Captions talk about the reel abstractly; never repeat points, stats, punchlines or CTA keyword from the reel.

- No stock images ever; draw vector art in brand palette. Brand/platform logos are fine.

- No music unless asked. Storyboard frames approved before any preview or final render.

- Low-RAM machine: render in JPG chunks, sequential; ask user to close heavy apps before long renders.

#### 1. SaaS video (Karma style, karma.business)

One-line DNA: one object, one line of text, one accent, loud UI sounds, three colour acts, ~30 seconds. Reference final: karma-saas-launch/renders/final/karma_launch_final.mp4. Latest motion reference: karma-subreddit-saas v5 (karma_own_your_subreddit_v5.mp4).

##### Story

- ONE hero UI object (e.g. a Reddit thread card) carries the story by changing state (5-6 states), never replaced.

- Through-line accent shape (orange upvote arrow) travels the whole reel and becomes the logo.

- Concrete believable example (real-feeling product + post title). Never "yourbrand" placeholders.

- Show the product working (Listen, Threads, Redditors, Rank, Plans), not only the problem.

- 28-32 s, script <= 90 words at ~3 words/s, beats ~2.4-3 s.

##### Text

- Headline only, no burned subtitles. Top band y 330-560, centred per line on x 540.

- General Sans 600, auto-fit <= 92 px, tracking -2%, max 2 lines. Nothing under 36 px.

- One orange word per headline (the payoff word). Words reveal on their spoken word: blur 14->0, rise 26->0, 100 ms stagger.

##### Picture

- Stage cream #f7f6f4, dotted grid (3 px dots / 40 px, ink 7%), drifting peach glows #ffb899.

- Three colour acts: light peach (story) -> orange flood (turn) -> ink night #0f1117 (plans + logo). Switch with a flood, not a cut.

- Only accent: Reddit orange #ff4500. Ink #0f1117, muted #6b6f76, cards white radius 36.

- One focus per moment; held UI always fully in frame (x 80-1000). Hero band y 650-1450; bottom third clear.

- Soft 3D Karma marks in corners (96-140 px), behind and blurred, never duplicating the hero.

- End: night mode, logo arrow lands (only spring), wordmark + tagline + karma.business pill, last 0.8 s still.

##### Motion

- "Insane" motion blur whole video: 12 sub-frames, 360 deg shutter; fast windows 540 deg / 18 sub-frames.

- Scenes morph into each other, no crossfades.

- Card turns every 2-5 s (CARD_IO kinds rise / flip / flyX / flyY / drop / pop, never same kind twice in a row). Card never blank > 0.1 s.

- Camera: punch-in up to 1.22 on impact words, +9% push per beat, -7% wind-up before exits, -42% pull-back reveal. Headline outside camera.

- Speed lines on flies/drops; shard burst + shockwave on biggest impact.

- Bad news = highlighter swipe + one-word slam ("Avoid."). Never a hand-drawn marker circle.

- Code to copy: karma-subreddit-saas/src/kinetic.js (KFAST must stay at END of file).

##### Sound

- SFX loud and dense: stem ~-15 LUFS, level with VO; light duck only. 70-80 cues per 30 s (v5: ~4 cues/s).

- Tick beds under counters/timers, mouse-click rolls on numbers, boom + hit on every chapter turn.

- Pops on every element arrival (rotated, pitch-shifted); whoosh family rotated; short real typing.

- Card turn triple: swipe-whoosh at T-0.2, swoosh at T+0.14, pop at T+0.36.

- Classic click loudest on key button press; chime tails only on resolved moments; UI sounds high-passed.

- Master mix -14 LUFS, true peak -1.5.

##### Karma copy rules

- Say "Redditor", never creator/influencer.

- Never paid / sponsored / ads / disclosed. No links in posts.

- No em or en dashes on screen. Never "8x" on screen. Humour never hits the viewer.

#### 2. Vox video (8x.business, LinkedIn reels)

8x.business = the LinkedIn reels: LinkedIn 3 Post Types (linkedin-post1), LinkedIn First 5 Posts (linkedin-5-posts, + 16:9), EGC Echo, UGC Video 1/2. Skill: vox-explainer-reel. Newer rules (from EGC Echo v3+ and 5 Posts v2) override the skill.

##### Workflow

- Script + VO from user (ElevenLabs Jon). All timing from VO word timestamps (faster-whisper, vad_filter=False).

- Stills first (scale 0.5) -> storyboard approval -> preview -> final. Every complaint becomes a rule in TASTE.md.

##### Layout + look

- No empty space; no overlapping elements; one hero per shot with real supporting UI/props tied to the VO.

- About 2.2 s per shot. ONE loud Anton key word per shot; narration small, word by word.

- No header pills, no chapter tracker, no progress bar, no HUD. No giant poster takeovers.

- No doodle confetti (DOODLES=false), no idle wobble or prop overshoot (IDLE=0).

- Colour: 8x violet #7A5CFF, navy, lilac; plus red = mistake, green = win (amber/yellow only if it fits). Payoff beats on violet.

- Background rotates per shot (desk / dots / paper / card / dark / violet) with slow drift.

- Faithful platform UI (full LinkedIn post card) with fictional people; real platform logos allowed (LinkedIn, X, Slack).

- Every prop must mean its word (trust = speedometer red->green, calls booked = week calendar filling).

- Stickers: matte paper-cutout, opaque, large, with shadow. Labels never repeat narration.

- Logo + URL only on end card.

##### Motion

- Real shutter motion blur on moving frames (DanKoe kit port); whip pans between cuts.

- Small camera punch on cuts, slow push per shot, pull-back into payoff; decaying 3-6 px shake on big landings only.

- Gloss only on violet surfaces; paper stays matte.

##### Sound

- No music. Crisp organic foley (paper, wood, stamp, book, air swish); sparse synth OK (sub under heroes, one riser).

- No sparkles, stars, dings, UI clicks, per-word ticks.

- Stem post-mix: widen SFX, cut VO -4 dB at 2.5k and -3 dB at 6.5k, light compression. -14 LUFS, TP <= -1.5.

##### 16:9 version

- Native re-layout per shot, never shrink the reel to one side. Subject dead centre, 8% safe area.

- One centred caption band at bottom; multi-prop shots spread across width. Storyboard approval before render.

##### Before posting (8x.business)

- Sign-off from Hemanya and Drishti; names in mockups fictional.
