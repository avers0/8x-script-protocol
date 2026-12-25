# 8x_UGC_Insights_Report_v2.docx


Source file: `Downloads/8x_UGC_Insights_Report_v2.docx`

#### 8x.social UGC research: what lifts reach, checked creator by creator

9 Dec 2026. Pool: 15,696 posts from 10,236 accounts (Instagram, TikTok, X, LinkedIn), posted 9 Dec 2024 to 9 Dec 2026. Version 2. Replaces the first-pass insights, which compared posts against the whole pool and mixed up 'good format' with 'big account'.

#### 1. Read this first

- Craft posts (P4: hooks, captions, editing, sound) are the one pillar that wins on both video platforms when a creator is compared with their own other posts. Instagram 2.06x (range 1.42 to 2.92, 58 creators). TikTok 1.29x (1.01 to 1.65, 100 creators).

- Off-pillar posts lose on every platform. 'Growth tips / other' runs 0.70x on Instagram, 0.71x on TikTok, 0.84x on X. A creator's general posts do worse than that same creator's niche posts.

- Raw numbers oversell. Instagram P4 looks 5.29x against the pool; inside each creator it is 2.06x. The gap is big accounts that happen to post craft tips.

- Voice-over video holds on Instagram (1.63x) and TikTok (1.61x). Text-on-screen video holds on Instagram (2.14x) and TikTok (1.40x).

- On Instagram, under 20 seconds wins (1.75x) and 65 seconds plus loses (0.76x). On TikTok length makes no difference once you compare a creator with themselves.

- 'Comment KEYWORD for the guide' is platform-specific. TikTok 0.61x (hurts). Instagram 1.24x (unclear). X 1.41x (helps).

- TikTok 'becoming a UGC creator' videos look weak in the pool (0.68x raw) but beat the same creator's other posts (1.28x, 95 creators). Good news for creator recruiting content.

- Brand-side posts (P5 manager voice, P1 brand case) have too few repeat posters to judge on Instagram. On X, manager voice leans up (1.22x, 0.96 to 1.57) but the range touches 1.

- Top comment asks: how long to reach $5k a month (2,015 likes), how to find brand emails (1,168), a rate card template (291), brands that pay for the video instead of views (329).

#### 2. How the numbers were made

Every post gets one reach number: views on Instagram, TikTok and X; likes + comments + saves on LinkedIn. Old posts have had longer to collect views, so age comes out first. Then each post is compared with its own creator's average. That removes follower count, niche and account age from the answer.

y        = log(1 + reach) - b * log(age_days)      b fitted per platform
y_adj    = y - mean(y for same creator)
lift     = exp( mean over creators of [ mean(y_adj | feature) - mean(y_adj | no feature) ] )
range    = 5th to 95th percentile of lift over 1,500 resamples of creators (seed 7)
raw lift = median(reach | feature) / median(reach on platform)

Who counts: creators with 4 or more posts who have both posts with the feature and posts without it. A feature needs 8 such creators to get a number at all.

| Verdict | Rule |
|---|---|
| holds (up) | whole range above 1 |
| holds (down) | whole range below 1 |
| no clear effect | range crosses 1 |
| thin | fewer than 15 creators, read as a hint only |

Age slope b: Instagram 0.675, LinkedIn 0.076, TikTok 0.782, X 0.077. Instagram and TikTok views keep climbing with age; X and LinkedIn barely move after day one.

##### Peer set

| Platform | Posts | Median reach | Creators | Creators with 4+ posts |
|---|---|---|---|---|
| Instagram | 4,244 | 20,397 | 2,779 | 162 |
| TikTok | 7,735 | 1,391 | 5,382 | 245 |
| X | 3,659 | 2,749 | 2,018 | 168 |
| LinkedIn | 58 | 42.5 | 57 | 0 |

- Removed 1 lyrics reel that the scraper caught by mistake.

- Removed 8 posts from platform-owned accounts (@creators, @mosseri, @tiktokcreators). They post with the platform's own reach and would skew any median.

- LinkedIn has 58 posts and no creator with 4 or more, so it gets no within-creator numbers in this report.

##### Re-tagging the 'Other' bucket

25.1% of posts sat in 'Growth tips / other'. A keyword pass over captions, hooks and the first 1,500 characters of each transcript moved some back into a pillar. No paid model calls. Share in Other after the pass: 0.215%.

to P4 if 2+ different craft words appear:
   hook, caption, sound effect, capcut, editing, b-roll, voice over,
   transition, lighting, script, filming, text on screen
to P2 (only if P4 did not match) if any of:
   what is ugc, start ugc, become a ugc, ugc creator, portfolio, first deal,
   first paid, rate card, pitch to brands, $X a month

| Platform | Moved to P2 | Moved to P4 |
|---|---|---|
| Instagram | 110 | 79 |
| TikTok | 218 | 75 |
| X | 48 | 35 |

The pass is rough. It can miss craft posts that use none of the words, and it can pull in a post that names two craft words in passing. The TikTok P4 result moved from unclear to 'holds (up)' after the pass, so treat that one as fresh.

#### 3. Pillars

##### Instagram

| Pillar | Posts | Raw | Within creator | 90% range | Creators | Verdict |
|---|---|---|---|---|---|---|
| Growth tips / other | 929 | 1.50x | 0.70x | 0.52 to 0.95 | 69 | holds (down) |
| P1 Brand case | 135 | 0.85x | 0.84x | 0.36 to 2.11 | 11 | thin |
| P2 Creator pull | 2,157 | 0.61x | 0.91x | 0.68 to 1.22 | 93 | no clear effect |
| P3 UGC culture | 253 | 1.50x | 1.02x | 0.72 to 1.47 | 35 | no clear effect |
| P4 Guru voice | 580 | 5.29x | 2.06x | 1.42 to 2.92 | 58 | holds (up) |
| P5 Manager voice | 190 | 0.64x | 0.46x | 0.22 to 0.92 | 14 | thin |

##### TikTok

| Pillar | Posts | Raw | Within creator | 90% range | Creators | Verdict |
|---|---|---|---|---|---|---|
| Growth tips / other | 1,912 | 0.90x | 0.71x | 0.57 to 0.89 | 109 | holds (down) |
| P1 Brand case | 222 | 0.59x | 0.94x | 0.70 to 1.30 | 21 | no clear effect |
| P2 Creator pull | 3,802 | 0.87x | 1.09x | 0.89 to 1.34 | 171 | no clear effect |
| P3 UGC culture | 508 | 1.46x | 0.84x | 0.55 to 1.29 | 46 | no clear effect |
| P4 Guru voice | 773 | 1.39x | 1.29x | 1.01 to 1.65 | 100 | holds (up) |
| P5 Manager voice | 518 | 2.59x | 0.71x | 0.46 to 1.09 | 31 | no clear effect |

##### X

| Pillar | Posts | Raw | Within creator | 90% range | Creators | Verdict |
|---|---|---|---|---|---|---|
| Growth tips / other | 541 | 0.69x | 0.84x | 0.72 to 0.97 | 92 | holds (down) |
| P1 Brand case | 296 | 1.38x | 1.18x | 0.97 to 1.43 | 61 | no clear effect |
| P2 Creator pull | 1,796 | 1.03x | 1.13x | 1.00 to 1.27 | 132 | no clear effect |
| P3 UGC culture | 366 | 0.85x | 0.72x | 0.60 to 0.88 | 68 | holds (down) |
| P4 Guru voice | 226 | 0.80x | 0.99x | 0.82 to 1.20 | 59 | no clear effect |
| P5 Manager voice | 434 | 1.44x | 1.22x | 0.96 to 1.57 | 49 | no clear effect |

- P4 craft is the only pillar with an up verdict on any video platform.

- P2 creator pull is the biggest pillar by volume (2,157 IG, 3,802 TT, 1,796 X posts) and sits at par: it neither helps nor hurts a creator's reach. On X it reaches the edge (1.13x, 1.00 to 1.27).

- P3 UGC culture loses on X (0.72x) and is flat elsewhere.

- P1 and P5 on Instagram have 11 and 14 repeat creators. Too few to call.

- TikTok P5 looks 2.59x raw and 0.71x within creator. The raw number came from a few big brand-side accounts, not from the topic.

#### 4. Format, hook, length and topic: what holds

##### Instagram

| Type | Pillar | Posts | Raw | Within creator | 90% range | Creators | Verdict |
|---|---|---|---|---|---|---|---|
| format | Video, no speech (text on screen) | 559 | 3.99x | 2.14x | 1.49 to 3.14 | 45 | holds (up) |
| format | Video with voice | 2,891 | 1.94x | 1.63x | 1.25 to 2.13 | 95 | holds (up) |
| format | Personal story | 690 | 0.82x | 1.33x | 1.08 to 1.65 | 92 | holds (up) |
| hook | First-person story | 336 | 0.77x | 1.34x | 1.03 to 1.75 | 65 | holds (up) |
| hook | Talks to 'you' | 276 | 0.76x | 0.59x | 0.43 to 0.81 | 50 | holds (down) |
| length | <20s | 860 | 2.28x | 1.75x | 1.27 to 2.42 | 57 | holds (up) |
| length | 65s+ | 1,521 | 0.68x | 0.76x | 0.59 to 0.98 | 93 | holds (down) |
| topic | Hooks, scripts & filming | 497 | 4.69x | 2.23x | 1.50 to 3.24 | 49 | holds (up) |
| topic | Negotiation, contracts & usage rights | 570 | 0.37x | 0.73x | 0.58 to 0.90 | 92 | holds (down) |

##### TikTok

| Type | Pillar | Posts | Raw | Within creator | 90% range | Creators | Verdict |
|---|---|---|---|---|---|---|---|
| format | Video, no speech (text on screen) | 822 | 1.97x | 1.40x | 1.08 to 1.83 | 78 | holds (up) |
| format | Video with voice | 4,575 | 1.90x | 1.61x | 1.34 to 1.93 | 163 | holds (up) |
| format | Step-by-step walkthrough | 716 | 3.78x | 1.54x | 1.15 to 2.09 | 98 | holds (up) |
| format | Comment-keyword CTA | 527 | 0.44x | 0.61x | 0.43 to 0.88 | 53 | holds (down) |
| hook | Number / result | 1,862 | 1.70x | 1.41x | 1.18 to 1.72 | 164 | holds (up) |
| hook | Statement / claim | 3,078 | 0.82x | 0.79x | 0.68 to 0.92 | 210 | holds (down) |
| topic | Becoming a UGC creator | 907 | 0.68x | 1.28x | 1.06 to 1.58 | 95 | holds (up) |
| topic | Negotiation, contracts & usage rights | 869 | 0.78x | 0.79x | 0.62 to 0.99 | 119 | holds (down) |
| topic | Other / general | 2,205 | 0.86x | 0.74x | 0.61 to 0.91 | 135 | holds (down) |

##### X

| Type | Pillar | Posts | Raw | Within creator | 90% range | Creators | Verdict |
|---|---|---|---|---|---|---|---|
| format | Photo / carousel | 736 | 1.75x | 1.38x | 1.18 to 1.61 | 87 | holds (up) |
| format | Comment-keyword CTA | 356 | 1.84x | 1.41x | 1.10 to 1.80 | 53 | holds (up) |
| format | Money claim | 1,014 | 1.75x | 1.21x | 1.03 to 1.40 | 99 | holds (up) |
| topic | Other / general | 624 | 0.70x | 0.80x | 0.71 to 0.91 | 95 | holds (down) |
| topic | Pitching & landing brand deals | 278 | 0.83x | 1.24x | 1.03 to 1.51 | 37 | holds (up) |
| topic | Platforms, agencies & marketplaces | 221 | 0.82x | 0.74x | 0.60 to 0.92 | 46 | holds (down) |

#### 5. What faded once each creator was compared with themselves

| Platform | Feature | Raw | Within creator | What it means |
|---|---|---|---|---|
| Instagram | Step-by-step walkthrough | 2.13x | 1.13x (0.87 to 1.43) | Big accounts post walkthroughs. The format itself adds little. |
| Instagram | Comment-keyword CTA | 1.82x | 1.24x (0.94 to 1.66) | Unclear. Keep it only where it serves a real download. |
| Instagram | P4 craft pillar | 5.29x | 2.06x (1.42 to 2.92) | Still the best result, at less than half the raw size. |
| TikTok | 65s and longer | 2.54x | 1.01x (0.85 to 1.24) | Long videos come from accounts that are already big. |
| TikTok | P5 manager voice | 2.59x | 0.71x (0.46 to 1.09) | A few large brand-side accounts carried the raw number. |
| TikTok | Step-by-step walkthrough | 3.78x | 1.54x (1.15 to 2.09) | Shrinks but holds. This one is real on TikTok. |
| TikTok | Saves, by pillar | 1.45% to 2.6% | all ranges cross 1 | Save-rate gaps are between creators, not between topics. |

Two went the other way: TikTok 'becoming a UGC creator' (raw 0.68x, within 1.28x) and Instagram 'personal story' (raw 0.82x, within 1.33x). Small accounts post these a lot, which drags the raw median down. The same creator does better with them.

#### 6. Saves (TikTok)

| Pillar or topic | Posts | Median save rate | Within creator | 90% range | Creators | Verdict |
|---|---|---|---|---|---|---|
| Growth tips / other | 1,251 | 1.45% | 0.84x | 0.69 to 1.02 | 77 | no clear effect |
| P1 Brand case | 133 | 2.21% | 1.01x | 0.74 to 1.43 | 14 | thin |
| P2 Creator pull | 2,560 | 2.33% | 1.01x | 0.88 to 1.16 | 129 | no clear effect |
| P3 UGC culture | 354 | 1.72% | 1.07x | 0.80 to 1.39 | 35 | no clear effect |
| P4 Guru voice | 553 | 2.6% | 1.10x | 0.95 to 1.29 | 84 | no clear effect |
| P5 Manager voice | 373 | 1.66% | 0.87x | 0.68 to 1.11 | 25 | no clear effect |
| Becoming a UGC creator | 576 | 2.44% | 1.10x | 0.95 to 1.26 | 73 | no clear effect |
| Brand side: hiring & creator programs | 373 | 1.66% | 0.87x | 0.68 to 1.11 | 25 | no clear effect |
| Guru mindset & scaling | 95 | 1.7% | 0.73x | 0.47 to 1.16 | 17 | no clear effect |
| Hooks, scripts & filming | 496 | 2.53% | 1.04x | 0.90 to 1.20 | 78 | no clear effect |
| Negotiation, contracts & usage rights | 592 | 2.53% | 1.02x | 0.90 to 1.16 | 93 | no clear effect |
| Other / general | 1,445 | 1.45% | 0.81x | 0.67 to 0.98 | 96 | holds (down) |
| Pitching & landing brand deals | 601 | 2.4% | 1.07x | 0.88 to 1.30 | 80 | no clear effect |
| Platforms, agencies & marketplaces | 238 | 1.73% | 1.34x | 0.97 to 1.87 | 15 | no clear effect |
| Rates, deals & UGC income | 496 | 2.21% | 0.94x | 0.79 to 1.11 | 80 | no clear effect |
| Upsells & retainers | 126 | 2.28% | 0.92x | 0.71 to 1.18 | 28 | no clear effect |

Craft posts have the highest median save rate (2.6%) and general posts the lowest (1.45%). Within creator, only 'Other / general' as a topic holds down (0.81x). The rest cross 1. Creators who get saves get them on most topics.

#### 7. What commenters ask, by pillar

| Pillar | Posts | Comments | Questions /100 | Tool asks /100 | Pain /100 | Skeptic /100 | 'Saving this' /100 |
|---|---|---|---|---|---|---|---|
| P1 Brand case | 15 | 612 | 12.7 | 1.1 | 0.5 | 0.7 | 11.6 |
| P2 Creator pull | 272 | 18,925 | 15.9 | 1.2 | 1.0 | 0.7 | 28.2 |
| P3 UGC culture | 8 | 576 | 14.6 | 0.5 | 1.4 | 1.0 | 29.2 |
| P4 Guru voice | 16 | 973 | 11.6 | 2.9 | 1.0 | 0.7 | 31.8 |
| P5 Manager voice | 20 | 889 | 17.2 | 1.6 | 2.0 | 0.9 | 12.8 |
| Growth tips / other | 12 | 870 | 13.2 | 0.8 | 0.5 | 0.3 | 8.7 |

Comments come from the subset of posts where comments were pulled, so the post counts are small outside P2.

##### P2 Creator pull

- Time to income: 'how long before $5k a month' (2,015 likes).

- First traction: how the first video got 10k views (1,036).

- Niche struggle: tech UGC not getting engagement (982).

- Pay model: wants deals that pay for the video, not views (329).

- Rate card template request (291). Rates confusion from a brand-new creator (225).

- Portfolio with zero brands: do I make sample videos? (207).

##### Growth tips / other

- One post drove almost all of these: 'how do you find the emails' (1,168), 'what do you write in the email' (121).

- Pain: 'emailed over 200 and no reply' (41).

##### P3 UGC culture

- Trust: 'was this an ad by the app?' (51).

- Marketplace fatigue: 35 campaign applications, no luck (32). Brands moving from base pay to $1 CPM.

##### P4 Guru voice

- Highest tool-ask rate (2.9 per 100): which app, how was this line effect made.

- Gate fears: 'does this apply with 16 followers'. Scam spotting: 'how can you tell what's a scam'.

##### P1 Brand case

- Process curiosity: 'how long did this take', 'did you get the contract?'.

- Confusion about spec work: 'you made a video without a contract?'.

##### P5 Manager voice

- Polluted. Top threads are affiliate-link questions and a concert-creator recruitment post. Few comments come from brand-side readers. Do not use this bucket to judge brand appetite.

#### 8. Example posts with verdicts

Each example: numbers, format compared with the pillar result, which side it talks to, how well it fits 8x, and a brief for 8x's own version. 'x pool' = views / platform median. 'x own' = views / that creator's median.

##### P1 Brand case

Evidence is thin within creator (IG 11 creators, TT 0.94x unclear, X 1.18x unclear). These examples prove the format can travel; they do not prove the pillar lifts reach.

@alexinugc, Instagram, 1 Nov 2026

Numbers: 81,090 views. 4.0x pool (median 20,397). 22.1x own (9 posts). 32s.

Format: Voice + step-by-step, under 40s. Voice video holds on IG (1.63x); step-by-step alone does not (1.13x).

Talks to: Creator-facing, but the content is brand behaviour: which ads brands keep paying for.

8x fit: High. 8x sees brand ad accounts and can say which UGC ads stay live.

Brief: 'The UGC ads brands keep paying for.' Screen-record Meta Ad Library, pick one brand, sort by run time, point at three ads live 60+ days, name each one's hook. Under 35s, voice-over.

Link: https://www.instagram.com/reel/DfMFINxTzeP/

@nathan.perdriau, TikTok, 18 Nov 2026

Numbers: 16,483 views. 11.8x pool (1,391). 18.4x own (5 posts). 857 saves = 5.2% (P1 median 2.21%). 115s.

Format: Voice, statement hook, tier list. Statement hooks run 0.79x on TikTok, so the tier list did the work.

Talks to: Brand and marketer-facing.

8x fit: High. A tier list of ad creative types is exactly the brand-case view 8x owns.

Brief: 'Every UGC ad type we've run, ranked.' S to D tier, one real 8x number per tier (spend, CPA or hook rate). Only numbers 8x can back. 60 to 90s, voice over a tier board.

Link: https://www.tiktok.com/@nathan.perdriau/video/7709450387488509190

@heyimtran, TikTok, 27 Oct 2025

Numbers: 61,606 views. 44.3x pool. 5.5x own (6 posts). 3,313 saves = 5.38%. 87s.

Format: Number hook (holds on TT, 1.41x) + walkthrough (holds on TT, 1.54x). Both levers present.

Talks to: Both. Creators learn the structure; brands learn what worked.

8x fit: High. One-ad teardown is repeatable as a weekly series.

Brief: 'Why this UGC ad hit 7.5M impressions.' Open on the number, then 4 beats: hook, problem, proof, close. One ad per post, 60 to 90s.

Link: https://www.tiktok.com/@heyimtran/video/7565944458433318174

##### P2 Creator pull

Flat within creator on IG (0.91x) and TT (1.09x), edge-up on X (1.13x). The 'becoming a UGC creator' topic holds on TT (1.28x). This pillar fills the creator pipeline; it will not lift reach by itself.

@cheyycreates, TikTok, 19 Sep 2026

Numbers: 770,532 views. 554x pool. 564x own (14 posts). 83,444 saves = 10.83% (P2 median 2.33%). 91s.

Format: Question hook (0.86x on TT, unclear) + numbered steps + walkthrough (1.54x). The steps carried it.

Talks to: Creator.

8x fit: High for recruiting. Step 1 (recreate real ads as samples) is advice 8x can stand behind.

Brief: 'How to land your first UGC deal with zero brands.' Five numbered steps, step 1 = recreate 4 live ads as portfolio samples. 60 to 90s, voice.

Link: https://www.tiktok.com/@cheyycreates/video/7687395850091384077

@antoineontheway, TikTok, 10 Apr 2026

Numbers: 375,837 views. 270x pool. 644x own (7 posts). 6,076 saves = 1.62%. 54s.

Format: Number hook + money claim. Money claims hold on X (1.21x), unclear on TT (1.21x, 0.82 to 1.77).

Talks to: Creator.

8x fit: Medium. Income claims pull clicks but cost trust. 8x can only use pay ranges from its own payouts.

Brief: 'What UGC is, in 50 seconds.' Definition, who pays, one honest pay range from 8x's own creator payouts. Under 60s.

Link: https://www.tiktok.com/@antoineontheway/video/7626941336243014925

@kaylayaps_, TikTok, 7 Jul 2026 (structure only)

Numbers: 1,982,354 views. 1,425x pool. 95x own (20 posts). 71,507 saves = 3.61%. 25s.

Format: Funnel-number hook: 80 emailed, 10 replied, 5 paid. Under 30s.

Talks to: Creator.

8x fit: Do not copy. Caption carries #pr and plugs an outreach tool, which breaks the no-PR rule. Keep only the funnel structure.

Brief: 'We sent 80 creator briefs. Here's who got picked.' Same funnel shape, told from the brand side. Under 30s.

Link: https://www.tiktok.com/@kaylayaps_/video/7659816261118971167

##### P3 UGC culture

Weakest pillar: 0.72x on X (holds down), flat on IG and TT. The examples below are outliers, and two read as sponsored.

@ugcbymackenzie, TikTok, 28 Mar 2026

Numbers: 72,886 views. 52x pool. 32x own (6 posts). 7,480 saves = 10.26%. 200s.

Format: Number hook ('tried 14 platforms'), long review. Long length is neutral on TT.

Talks to: Creator.

8x fit: Low as a copy. Rating marketplaces from 8x's account means rating competitors. Use the pain instead.

Brief: 'Why you applied to 35 campaigns and got none.' Brand-side reasons applications get skipped. 45 to 60s.

Link: https://www.tiktok.com/@ugcbymackenzie/video/7622362200006577438

@joshiugc, TikTok, 11 Feb 2026

Numbers: 168,184 views. 121x pool. 7.5x own (28 posts, a solid baseline). 11,429 saves = 6.8%. 122s.

Format: Statement hook, walkthrough, personal story.

Talks to: Creator.

8x fit: Medium. Same competitor issue as above.

Brief: Skip as a format. Mine the comments for questions about where paid work comes from.

Link: https://www.tiktok.com/@joshiugc/video/7605606633883847958

@kaidingibson_, TikTok, 4 Nov 2026 (flag)

Numbers: 833,254 views. 599x pool. 827x own (5 posts). 55,867 saves = 6.7%. 69s.

Format: Quit-my-job story into an app pitch.

Talks to: Creator.

8x fit: None. Top comment asks if it is a paid ad for the app (51 likes). Reads as sponsored.

Brief: None. Its comment section is the useful part: base pay moving to $1 CPM, 35 applications with no reply.

Link: https://www.tiktok.com/@kaidingibson_/video/7704400877875907853

##### P4 Guru voice

The pillar with the evidence: IG 2.06x, TT 1.29x within creator. Highest TikTok save rate (2.6%) and highest tool-ask rate in comments.

@ugcwithnyomi, TikTok, 9 Nov 2025

Numbers: 2,191,910 views. 1,576x pool. 26x own (14 posts). 171,882 saves = 7.84%. 25s.

Format: List of CapCut sound effects, episode 3 of a series. Under 30s.

Talks to: Creator.

8x fit: High. A series format 8x can run weekly.

Brief: 'Sound effects brands approve.' One effect per beat, shown on a real UGC clip. Series, under 30s.

Link: https://www.tiktok.com/@ugcwithnyomi/video/7570800877900975393

@jennasharp13, TikTok, 26 Mar 2026

Numbers: 709,331 views. 510x pool. 39x own (5 posts). 40,128 saves = 5.66%. 43s.

Format: 'This is your next hook': one product swipe-out effect, step by step. Walkthrough holds on TT.

Talks to: Creator.

8x fit: High. One hook per post fits 8x's hook library.

Brief: 'Your next hook.' One visual hook per post: show it, then the 3 edit steps. 30 to 45s.

Link: https://www.tiktok.com/@jennasharp13/video/7621698018009468168

@ugcwithademide, TikTok, 9 Nov 2026

Numbers: 219,146 views. 158x pool. 73x own (9 posts). 17,732 saves = 8.09%. 52s.

Format: Question hook, exact settings (font, letter spacing).

Talks to: Creator.

8x fit: High. Exact settings are easy to make and easy to save.

Brief: 'Caption settings that read on mute.' Font, size, spacing, position, with before and after. Under 45s.

Link: https://www.tiktok.com/@ugcwithademide/video/7706196603039763745

@paulinaplan.ugc, TikTok, 26 Jun 2025 (moved from Other by the re-tag)

Numbers: 492,750 views. 354x pool. 377x own (6 posts). 35,721 saves = 7.25%. 21s.

Format: '5 visual hooks', under 25s.

Talks to: Creator.

8x fit: High. Proof the re-tag caught real craft posts.

Brief: '5 opening shots for a skincare ad.' One category per post. Under 25s.

Link: https://www.tiktok.com/@paulinaplan.ugc/video/7520214487039872279

##### P5 Manager voice

Thin on IG (14 creators), 0.71x unclear on TT, 1.22x leaning up on X. Most posts tagged P5 are creator-facing in practice.

@madiframe, TikTok, 19 Oct 2026

Numbers: 67,741 views. 48.7x pool. 13.5x own (5 posts). 547 saves = 0.81%. 52s.

Format: Ex-corporate explains how a brand plans a creator campaign: moment, brief, required and optional messaging.

Talks to: Brand process, told to creators.

8x fit: Highest P5 fit in the set. 8x writes these briefs.

Brief: 'What happens before a creator sees the brief.' Walk one brief from launch date to must-say lines. 45 to 60s.

Link: https://www.tiktok.com/@madiframe/video/7698423609840143629

@ColinMaddenUGC, X, 8 Sep 2026

Numbers: 4,492 views. 1.6x pool (2,749). 2.1x own (11 posts). 135 bookmarks = 3.01%.

Format: 'Creator army' system for organic UGC. Claims 290M views in 9 months (not checked).

Talks to: Brand and founder.

8x fit: Strong topic fit, weak numbers. X is the one platform where manager voice leans up.

Brief: X thread: 'How we run 40 creators for one brand.' Roles, weekly cadence, one real number. Photo or carousel (1.38x on X).

Link: https://x.com/ColinMaddenUGC/status/2097408010025123850

#### 9. What to make next

The mix below is a judgment call built on the numbers above, not an output of the model.

| Share | Pillar | Where | Format rules from this data |
|---|---|---|---|
| 40% | P4 craft | IG + TT | Voice-over or text-on-screen. IG under 20s. TT walkthrough steps. Number or result hook on TT. |
| 25% | P2 becoming a creator | TT first | Numbered steps. No 'comment KEYWORD' on TikTok (0.61x). Answer the top comment asks. |
| 15% | P1 ad teardowns | TT + IG | One ad per post, open on its number. Test for 8 weeks; evidence is thin. |
| 10% | P5 manager voice | X | Photo or carousel posts, keyword CTA allowed on X (1.41x). |
| 10% | Tests | any | Personal story on IG (1.33x), pitching on X (1.24x). |

- Drop: general growth tips (down on all 3 platforms), negotiation and contracts topic (0.73x IG, 0.79x TT), 'talks to you' hooks on IG (0.59x), statement hooks on TT (0.79x), 65s+ on IG (0.76x).

- Answer these in content: time to first $5k month, where to find brand emails, rate card, portfolio with no brands, pay per video vs per view.

#### 10. Limits

- LinkedIn: 58 posts, no repeat creators. No within-creator numbers.

- Instagram data has no follower counts, so the within-creator step is the only size control there.

- Most posts are from the second half of 2026; older trends are under-weighted.

- P1 and P5 have few repeat creators on Instagram. Treat those rows as hints.

- The Other re-tag uses keyword rules, not a model. Some craft posts stay in Other and some general posts got pulled in.

- Comment numbers cover only the posts with comments scraped (12 to 272 posts per pillar). P5 comments are dominated by affiliate and recruiting threads.

- Within-creator lift shows what a feature does for a given creator. It does not promise the same lift for a brand-new account.
