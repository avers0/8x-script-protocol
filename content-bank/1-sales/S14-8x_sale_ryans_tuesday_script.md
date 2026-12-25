# 8x_sale_ryans_tuesday_script.docx


Source file: `Downloads/reel-breakdowns/8x_sale_ryans_tuesday_script.docx`

#### 8x.sale reel: Ryan's Tuesday

Faceless motion reel, AI voice-over, about 95 s, close to telotree's 101 s top reel. Format taken from @telotree's best reels: one named founder, a THE OLD WAY beat, counters that move, a white pill label on every beat, and the product held back until the twist. Look stays 8x.sale (white/ink, blue #129BE4), not telotree's purple grid.

#### Hook options

- A (pick): Meet Ryan. He sells software to roofing companies, and last month he booked zero demos.

- B: You sent four hundred cold emails last month and got two replies. One of them said unsubscribe.

- C (twist first): Six demos showed up on Ryan's calendar this Tuesday, and he didn't book a single one.

- D (STOP opener, like telotree 06): Stop cold emailing roofers. They read it in the truck and delete it before the light turns green.

Why A: telotree's two biggest reels (101 s, 84 s) open on a named person and follow that person to the end. A sets up Ryan, and the super hook gives the twist as an open loop.

#### Script

| Beat | Time | Pill | On screen | Voice-over |
|---|---|---|---|---|
| Stakes | 0-6s | YOUR EMAIL: UNREAD | Inbox row 'Quick question, Ryan' with a grey unread dot. Beside it a phone screen glows: 'Call in progress 02:41'. | [urgent] Right now a competitor is on the phone with the buyer you emailed on Monday. |
| Hook | 6-12s | MEET RYAN | Stick figure Ryan at a desk. Counter top right: DEMOS THIS MONTH 0. Hard hit SFX on the cut. | [matter-of-fact] Meet Ryan. He sells software to roofing companies, and last month he booked zero demos. |
| Super hook | 12-18s | TUESDAY | Calendar slides in. Six blue blocks drop onto Tuesday one by one, a tick per block. | [leaning in, intrigued] This Tuesday he opened his calendar and found six demos he never booked. |
| Content: THE OLD WAY | 18-27s | THE OLD WAY | Three counters stacked: EMAILS SENT 0→400, REPLIES 0→2, DEMOS 0. One reply card flips open: 'unsubscribe'. | [dry] Here's how his month went before that. Four hundred cold emails, two replies, and one of the replies asked him to unsubscribe. |
| Content | 27-39s | CALLING HIMSELF | Call list. Counter DIALS: 40 on Monday, 9 on Thursday, 0 on Friday. A bug-report tab slides over the list and stays. | [sighs] So he tried calling them himself. Forty calls on Monday, nine on Thursday, and by Friday a product bug had eaten the whole afternoon and the call list never got opened again. |
| Content: twist | 39-48s | WHO BOOKED THESE? | Back to Tuesday. Zoom on one block: 'Demo: Mike, Lone Star Roofing, 10:30'. Ryan's stick figure scratches his head. | [slower, deliberate] The six people on his calendar had never heard Ryan's voice. Three weeks earlier he handed his list to a calling team. |
| Content: step 1 | 48-55s | LIST BUILT | Map of Texas and Florida fills with dots. Counter OWNERS WITH DIRECT NUMBERS 0→4,000. | [clear] First they built the list: roofing company owners in Texas and Florida, each one with a direct number. |
| Content: step 2 | 55-66s | 700 DIALS A DAY | Phone mockup with Ryan's script pinned on screen. Counter DIALS TODAY climbs to 700, fast ticks. | [steady] Then the reps started calling, around seven hundred a day, with Ryan's script and his answers to pushback on the screen for the whole call. |
| Content: step 3 | 66-79s | SPRING PILE / SHOW ME | Calls sort into two stacks. Left: 'call me in spring'. Right: 'show me'. Each 'show me' card flies into the calendar. DEMOS 0→2→6. | [clear] Plenty of owners hang up. The ones who say call me in spring go on a list for spring, and the ones who say show me get a time slot on Ryan's calendar. |
| Pattern interrupt | 79-83s | 10:30 | Phone buzzes, notification drops: 'Demo with Mike starts in 5 min'. Notification ding, then silence for half a beat. | [dry, a little amused] Ryan's only job now is showing up at ten thirty. |
| Content: loop | 83-89s | WE DIAL. YOU SELL. | Loop diagram: YOUR LIST → 8x REPS → YOUR CALENDAR → back to list. 8x.sale logo in the middle node. | [warm] That's what we built 8x Sales for. We do the dialling, and Ryan does the selling. |
| CTA | 89-96s | DM "CALLS" | Instagram DM box types out CALLS. Calendar with six demos behind it, blurred. | [warm, inviting] If you want a Tuesday like Ryan's, DM us CALLS and we'll look at your market together. |

#### VO only (paste into ElevenLabs)

[urgent] Right now a competitor is on the phone with the buyer you emailed on Monday.

[matter-of-fact] Meet Ryan. He sells software to roofing companies, and last month he booked zero demos.

[leaning in, intrigued] This Tuesday he opened his calendar and found six demos he never booked.

[dry] Here's how his month went before that. Four hundred cold emails, two replies, and one of the replies asked him to unsubscribe.

[sighs] So he tried calling them himself. Forty calls on Monday, nine on Thursday, and by Friday a product bug had eaten the whole afternoon and the call list never got opened again.

[slower, deliberate] The six people on his calendar had never heard Ryan's voice. Three weeks earlier he handed his list to a calling team.

[clear] First they built the list: roofing company owners in Texas and Florida, each one with a direct number.

[steady] Then the reps started calling, around seven hundred a day, with Ryan's script and his answers to pushback on the screen for the whole call.

[clear] Plenty of owners hang up. The ones who say call me in spring go on a list for spring, and the ones who say show me get a time slot on Ryan's calendar.

[dry, a little amused] Ryan's only job now is showing up at ten thirty.

[warm] That's what we built 8x Sales for. We do the dialling, and Ryan does the selling.

[warm, inviting] If you want a Tuesday like Ryan's, DM us CALLS and we'll look at your market together.

238 words, about 96 s at 2.6 words a second. telotree's two biggest reels run 84 s and 101 s, so this length fits. To cut to about 85 s, drop the CALLING HIMSELF beat.

#### Camera: slight handheld shake

telotree frames are never locked off. The whole frame drifts a little, like a phone held over the screen. Measured on 6 of their reels (optical flow, 720 px wide source), scaled to our 1080 x 1920 export:

- Position drift: about 10-30 px total travel at 1080 wide (about +/-6-12 px from centre). Slow and smooth, not random per frame.

- Speed: one sway every 0.5-1 s (about 1-2 Hz). Use smooth noise (Perlin / wiggle with low frequency), never a per-frame jitter.

- Rotation: tiny, about +/-0.1-0.2 deg. Enough to feel alive, not enough to read as tilt.

- Scale: up the frame 102-103% so the drift never shows an edge.

- Keep it on every shot, same strength all reel. On the 10:30 ding beat, a quick 2-frame bump (+8 px) sells the notification hit.

- Starting values for After Effects: wiggle(1.5, 8) on position, wiggle(1.2, 0.15) on rotation. For Remotion/MotionSmith: noise2D(frame/20) * 8 px on x and y.

#### Before posting

- Ryan, Lone Star Roofing, 400 emails, 4,000 owners and the six demos are a made-up example. Either add a small 'example' tag on screen or swap in a real client's numbers with their OK.

- 700 dials a day sits inside the 500-1,000 range 8x Sales already states. Keep it inside that range.

- DM CALLS starts a chat. Someone has to answer those DMs the same day.

- VO: house voice is Jon on eleven_v4. Strip the [tags] before sending text to Jon; they are delivery notes for the edit.

- Hard hit SFX on the first cut (Stakes into Hook). Something on screen moves every 3 s or so.

- Music: low synth bed under the VO, ducked hard on the 10:30 ding.
