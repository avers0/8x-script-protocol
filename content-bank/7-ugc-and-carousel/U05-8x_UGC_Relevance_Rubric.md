# 8x_UGC_Relevance_Rubric.docx


Source file: `Downloads/8x_UGC_Relevance_Rubric.docx`

#### Relevance Rubric: what stays in the 8x.social UGC research pool

Version 2, 9 Dec 2026. Code: scripts/rubric.py (rules and gates), scripts/apply_jev.py (applies them). Rule ids R1 to R9 and gate ids G1 to G5 match the code one to one. If the code and this file disagree, the code is wrong until this file is changed and the change is logged in section 14.

##### 1. Why this pool exists

8x.social is a creator network. A brand approves one brief. Creators from a network of 250,000+ in 140+ countries make it their own and post it from their own accounts, every day. First videos land in 3 to 5 days. Brands either run it themselves (Self Service: post jobs, creators apply, 7-day trial) or let 8x run it (Full Service: strategy, hooks, creator sourcing, payments, reporting). Clients include [client names removed].

The research pool exists to feed 8x.social's own content. That content has one job: make 8x.social the UGC guru, the account that brands and creators go to when they want to understand UGC. Every post we keep must be something 8x could learn from, react to, or build a post on.

###### 1.1 The five content pillars

Every kept post should serve at least one pillar. The pillars come from the brief given on 9 Dec 2026.

| # | Pillar | Who it speaks to | What 8x wants to say | What a useful source post looks like |
|---|---|---|---|---|
| P1 | Brand case | Founders, growth leads, marketing managers | Why UGC and creator content works, why one-off influencer posts don't compound, why many creators beat one big one | A marketer explaining micro-influencers, stealth seeding, organic distribution, UGC ads beating studio ads, a case study with numbers |
| P2 | Creator pull | UGC creators, would-be creators | Why good creators should work with 8x: paid per approved post, no follower minimum, real brands | Creators talking about landing deals, rates, pitching, portfolios, first PR package, first month of UGC income, brand-deal complaints |
| P3 | UGC culture | Both sides, plus the industry | UGC as a movement and an industry, not one brand's ad | Trend calls ("slideshows had their run"), industry news, creator-economy shifts, inbox screenshots, "creators to study" lists |
| P4 | Guru voice | Both sides | How UGC educators teach: frameworks, hooks, do and don't | UGC hook formulas for brand ads, filming and lighting for UGC, AI-UGC tools, brief templates, "stop doing this in your UGC" |
| P5 | Manager voice | Brands, agencies, campaign runners | How the people who run campaigns talk: what they pick, what they reject, what breaks | "Why I ignored your pitch as a marketing manager", casting calls with specs and pay, campaign post-mortems, distribution playbooks |

###### 1.2 The single keep test

Would a UGC guru, a brand marketer, or a UGC campaign manager learn something from this post, or talk about it?

If yes for any pillar, keep. If the post is only the content itself (a makeup look, a product demo) or is about something else (a vlog, generic follower growth, a crypto launch), drop. If unsure, keep (rule R9).

##### 2. Buckets

Every post with niche == "mkt" ends in exactly one bucket.

| Bucket | Stored as | Shown where | Meaning |
|---|---|---|---|
| keep | niche: "mkt" | Main dashboard, all tabs | In scope for one or more pillars, or unsure |
| comp | niche: "comp" | Who tab, competitor section only | Posted by a competitor account. Never judged, never mixed into the main pool |
| off | niche: "off", niche_why: "rubric Rn: reason" | Nowhere on the dashboard | Out of scope. Kept in posts.json so any drop can be audited or reversed |

Every judged post also carries rubric: "Rn" and its raw model answers in jev, so any decision can be traced to the rule that made it.

##### 3. What the model is asked

The model is TypeSafe Jev (jev-1.14.0). Each question is a Noul: a yes/no question answered as a probability from 0 to 1. Jev reads the platform, the caption with hashtag runs and keyword dumps stripped (up to 1,500 characters), and the spoken words when we have a transcript (up to 2,500 characters). It never sees views, likes, follower counts or the author's name.

###### 3.1 Thresholds

answer >= 0.70   ->  YES

answer <  0.30   ->  NO

0.30 .. 0.70     ->  UNSURE (the band)

###### 3.2 Pass 1: asked of every post (scripts/jev_relevance.py, cache data/jev_cache.jsonl)

| Key | Question, in short | Role |
|---|---|---|
| trade | Is this post about the business of brands paying creators for content? UGC, influencer or creator marketing, brand deals, sponsorships, pitching, rates, income from brands, creator or affiliate programs, UGC ads, agencies and platforms that connect the two. Either side counts. | The main keep signal. Covers P1, P2, P5 and most of P3 |
| lifestyle | Is this mainly personal lifestyle, vlog, comedy, music, news, drama or entertainment? | Drop signal, only used in the band |
| growth | Is this generic social media growth or editing advice (go viral, get followers) with no brand-work angle? | Drop signal, only used in the band |
| product_ad | Is this simply an ad or demo for one product, where the product is the topic? | Drop signal, only used in the band |

###### 3.3 Pass 2: asked only when trade < 0.70 (scripts/jev_pass2.py, cache data/jev_pass2.jsonl)

| Key | Question, in short | Role |
|---|---|---|
| showcase | Is this post only the content itself (makeup look, GRWM, outfit, recipe, unboxing, product demo), where the link to UGC comes only from hashtags, tags or a keyword list? Answer no if the words say anything about the work: pitching, getting hired, rates, results, how the creator makes brand content, or a brand looking for creators. | Catches UGC portfolio pieces that hashtags make look on-topic |
| ugc_craft | Is this advice, a tool or behind-the-scenes about making UGC or ads for brands (filming, lighting, editing, sound, hooks, scripts, AI tools), where the words say it is for UGC, brand ads, product videos or brand clients? Answer no for general content tips with no UGC or brand-ad angle. | Rescues P4 guru-voice posts that the trade question misses |

Pass 2 exists because pass 1 had two blind spots. First, a GRWM tagged #ugc #ugccreator reads as on-topic on hashtags alone. Second, "these sound effects instantly elevate UGC" is not about money changing hands, so trade scored it low, yet it is exactly the guru content 8x wants.

##### 4. The decision table (strict order)

Rules run top to bottom. The first rule that fires decides. Nothing after it is read.

| Rule | Condition | Bucket | Why it sits here |
|---|---|---|---|
| R1 | Author is in data/competitor_accounts.json or data/competitors.json | comp | Competitor content is studied separately and never judged for relevance |
| R2 | Post id is in data/jev_overrides.json | keep or off, as listed | A human call beats the model. Each override names who and when |
| R3 | No pass-1 answer yet (not scored, or the call failed) | keep | A failed or missing call is never a "no" |
| R4 | trade >= 0.70 | keep | Clearly about the brand-creator trade |
| R5 | showcase >= 0.70 | off | Product-only content; UGC appears only in tags |
| R6 | ugc_craft >= 0.70 | keep | Craft advice for making UGC or brand ads (P4) |
| R7 | trade < 0.30 | off | Clearly not about the trade, and pass 2 found no craft angle |
| R8 | Band, and max(lifestyle, growth, product_ad) >= 0.70 | off | Unsure on trade, but clearly something else |
| R9 | Band, nothing else clear | keep | Unsure is a keep |

Two consequences of the order are deliberate:

R5 runs before R6. If a post is a product showcase, a craft score cannot rescue it. The e.l.f. GRWM portfolio piece scored 0.93 on showcase; it stays dropped whatever its craft score.

R6 runs before R7. A post can score near zero on trade and still be kept for craft. "Stop overcomplicating your UGC shots" scored trade < 0.30 and ugc_craft 0.96. It is kept.

When pass 2 has not run yet for a post with trade < 0.70, R5 and R6 are skipped and the reason text ends with "(pass 2 pending)". Gate G3 counts these as pending, so posts.json is never written while pass 2 is incomplete.

##### 5. Keep criteria, pillar by pillar

These are the kinds of post the rubric must keep. Real examples come from the pool; the G1 tag means the post is in the gold set as a keep.

###### P1 Brand case: keep when the post argues, shows or measures why brands should use creators

Keep: - "Brands if you're looking for people to promote your brand, PLEASE look at micro influencers" (X, G1) - "Want to know how to find micro-influencers for your brand? I've explained the complete process" (Instagram, G1) - "Lisa held a cup of HEYTEA. No collab. No ad. Just pure stealth seeding in action." (X, G1) - Case studies with numbers: views, cost per video, sales from creator content - UGC ads versus studio ads, organic distribution through many accounts, creator programs

Do not keep just because a brand is named. A brand's own product ad is not a brand case (see D3).

###### P2 Creator pull: keep when a creator talks about the work of getting and doing brand deals

Keep: - "The actual email I send to hundreds of brands... less than 50% response" (Instagram, G1) - "From my first PR package to now: 3 tips that actually worked" (Instagram, G1) - "How to Negotiate Brand Deals as a UGC Creator (Add-Ons That Increase Your Pay)" (TikTok, G1) - "My first month of UGC and I genuinely cannot believe the results" (TikTok, G1) - "Step 1: apply to the Amazon Influencer Program" (Instagram, G1) - "GIFTING (Part 1): how to get gifted products and turn those into paid work" (Instagram, G1) - Rates, portfolios that explain how to land work, pitching, payment complaints, bad-brief stories

The test is what the words say about the work. A creator filming a product and tagging #ugccreator is not talking about the work (see D3).

###### P3 UGC culture: keep when the post treats UGC or the creator economy as a whole

Keep: - "Your UGC strategy has an expiration date. Slideshows had their run in 2024." (X, G1) - "People think being a creator is just about posting content, but LTK shows how it can grow into..." (TikTok, G1) - "Top 10 creators to study" (kept by override R2, user, 9 Dec 2026) - Platform programs and policy changes for creators, industry news, creator-economy trends, inbox screenshots from brands

###### P4 Guru voice: keep when the post teaches how to make UGC or brand ads

Keep: - "If you're creating UGC content today, these three hooks will enhance your brand concepts" (X, G1) - "These sound effects instantly elevate UGC" (kept by R6, craft 0.96) - "Stop overcomplicating your UGC shots" (kept by R6, craft 0.96) - "Best video model for creating AI UGC" (kept by R6, craft 0.99) - "You don't need a camera crew to create high-converting UGC ads anymore" (Instagram, G1) - Hook lists written for brand ads, brief templates, editing for UGC deliverables

Drop the same advice when it has no UGC or brand-ad angle: "50+ viral hooks" for growing any account is D2.

###### P5 Manager voice: keep when someone who runs campaigns says what they pick, reject or need

Keep: - "Unfair reasons I ignored creator pitches as a marketing manager" (Instagram, G1) - "UGC OPPORTUNITY: looking for female creators (30 to 45) for a haircare brand campaign" (X, G1) - "HIRING UGC CREATOR! US, Australia or Canada, supplement brand, $20..." (X, G1) - "Your SaaS will die broke if you suck at distribution" (Postiz; kept, user call 9 Dec 2026: distribution through creators is on topic) - Casting calls, campaign post-mortems, what agencies look for, distribution playbooks that run through creators

##### 6. Drop criteria

A post is dropped only by R2 (a human), R5, R7 or R8. These are the types each rule exists to catch.

| Code | Type | Caught by | Real examples (G0 = gold drop) |
|---|---|---|---|
| D1 | Lifestyle, vlog, comedy, entertainment with no lesson about brand work | R7, R8 | "Your weekend is also for living, not just recovering" (G0); "Join me for some relatable content from a 26 year old girl who works in social" (G0) |
| D2 | Generic growth or go-viral advice with no UGC or brand-ad angle | R7, R8 | "Let's grow together, drop your @ below" (G0); "You don't need a fancy setup or perfect editing" (G0); "Comment HOOKS for 50+ viral hooks" |
| D3 | Product showcase: the content itself, UGC only in hashtags | R5, R8, R2 | "GRWM with e.l.f." portfolio pieces (dropped by override, user, 9 Dec 2026); "The cutest mini perfume set for Christmas #ugc"; "Save idea for your next video" (G0) |
| D4 | Other business: ecommerce diaries, side hustles, crypto, general AI marketing, with no creator angle | R7, R8 | "Day 3, £0 to £1m with our new brand" (G0); "$FFG utility token launch" (G0); "If I were to start a side hustle" (G0); "My full AI marketing engineer playbook" (G0) |

Competitor posts are never a drop. They go to comp (R1).

##### 7. Edge cases and how to call them

| Situation | Call | Reason |
|---|---|---|
| UGC portfolio piece where the caption explains how it landed the client | Keep | The words talk about the work (P2) |
| UGC portfolio piece with only a product, a look and hashtags | Drop (R5) | Content itself, not about the work |
| "5 hooks, one product" showing hook variations for a brand | Keep if the words teach the hooks; drop if it is just the clips | Judge the words, not the format |
| A paid or brand account promoting a creator platform | Keep, and it may be tagged paid downstream | Still about brands and creators |
| A competitor of 8x posting anything | comp (R1) | Studied separately |
| Non-English post about brand deals | Keep | Language never matters, only meaning |
| Video with no transcript and a thin caption | Whatever the words support; usually R7 | Known limit, see section 12 |
| Generic editing tutorial that ends "great for UGC too" | Usually keep via R6 only if the UGC angle is in the words, not a tag | Craft must be for UGC or brand ads |
| AI-UGC tools (avatar ads, AI product videos) | Keep (R4 or R6) | Brands use these as UGC ads; it is part of the UGC conversation |
| Brand content strategy without creators ("why your brand needs a social show") | Rubric keeps it (R9, unsure); gold marks it drop | Borderline P1. Accepted miss, see section 12 |
| Affiliate programs (Amazon Influencer, LTK) | Keep | Creator income from brands (P2) |
| Creator complaining about a brand that ghosted them | Keep | P2 and P3: this is the culture |
| Influencer drama or gossip with no lesson about the work | Drop (D1) | Entertainment |

##### 8. Strict guidelines

These apply to anyone changing the rules, adding overrides, or labelling gold posts.

Judge by the words, never by the hashtags. #ugc #ugccreator on a lipstick swatch does not make it a UGC post. The cleaner strips hashtag runs and keyword lists before Jev sees the caption.

Never judge by numbers. Views, likes and follower counts do not enter the decision. A 5M-view post is dropped as easily as a 50-view one.

Language does not matter. A Portuguese post about creator deals is as on-topic as an English one.

Unsure is a keep. Only clear signals drop a post. The band (0.30 to 0.70) keeps unless another Noul is a clear yes.

A failed call is never a no. Missing or errored scores keep the post (R3) and block the write via G3 until filled.

Competitors are never judged. R1 runs first, so a competitor's off-topic post cannot leak into or out of the main pool.

Do not tune a rule to fix one post. Use an override (R2). Change a question or threshold only when a pattern shows up across several posts in the audit.

Every override names who and when. Format: "reason (who, D Mon YYYY)". Gate G5 rejects anything else. An id may not be on both lists.

Any rule change reruns the gold set. Run python scripts/apply_jev.py --dry-run; if any gate fails, the change does not ship.

The gold set is fixed during a run. Add gold labels only between runs, and log the addition in section 14.

Drops are reversible. Nothing is deleted. Off posts stay in posts.json with the rule and reason that dropped them.

The doc and the code move together. A rule change without a matching edit here, and a changelog line, is not done.

##### 9. Gates (checked before posts.json is written)

apply_jev.py refuses to write when a gate fails, unless run with --force. Never use --force to ship a gate failure; it exists for debugging.

| Gate | Check | Threshold | Why |
|---|---|---|---|
| G1 | Gold keep posts that the rubric drops | 0 | Losing a known-good post is the worst error |
| G2 | Share of gold drop posts that the rubric drops (excluding R1 and R3) | at least 80% | The filter has to do real work |
| G3 | Share of judged posts unscored (R3) or pass-2 pending | at most 1% | No write on a half-finished run |
| G4 | Share of the scored pool dropped | 5% to 25% | Below 5% the filter is asleep; above 25% it is eating the pool |
| G5 | Overrides missing "(who, date)", or on both lists | none | Every human call is traceable |

Gold set: data/gold_labels.json, 42 posts (31 keep, 11 drop), labelled by hand on 9 Dec 2026.

##### 10. Audit procedure (every run)

The dry run prints a seeded random sample of 10 drops and 10 rescues or band keeps (R6, R9). For each:

Read the caption and, for videos, the first lines of the transcript.

Apply the single keep test from section 1.2. Name the pillar if it is a keep.

Compare with the rubric's bucket.

One-off disagreement: add an override with who and date.

Same disagreement on 3 or more of the 20: write it up as a pattern, propose a question or threshold change, rerun the gold set, and log it.

Also read the "top drops by views" list. High-view drops are the most costly if wrong, so each one gets a second look.

##### 11. Run procedure

Run on Windows with UTF-8 output. Set TYPESAFE_API_KEY in your own shell first; it is never written to files or logs.

PYTHONIOENCODING=utf-8 python scripts/jev_relevance.py --all --workers 32 --max-usd 1.0

PYTHONIOENCODING=utf-8 python scripts/jev_pass2.py --workers 12 --max-usd 0.15

PYTHONIOENCODING=utf-8 python scripts/apply_jev.py --dry-run

(read gates, buckets, audit samples; add overrides if needed)

PYTHONIOENCODING=utf-8 python scripts/apply_jev.py

PYTHONIOENCODING=utf-8 python scripts/dash_data.py

Both Jev scripts resume from their JSONL caches. Rerunning only calls posts that have no answer yet. Budget cap for the whole job: $1.00 (user, 9 Dec 2026). Cost: about $0.04 per million tokens.

##### 12. Known limits and accepted misses

| Item | Effect | Plan |
|---|---|---|
| About 715 videos have no transcript locally; Jev sees only the caption | Thin captions ("this was in my inbox this week #brandpartnerships") can fall to R7 | Pull transcripts from the GPU pod and rescore those posts |
| "Day 3, £0 to £1m with our new brand" (gold drop) scores trade 0.71 | Kept by R4 | Accepted. Add an override if it shows in the dashboard |
| "Why your brand needs a social show" (gold drop) sits in the band | Kept by R9 | Accepted. Under P1 it is arguably a keep |
| "Unfolding new dreams" and generic CapCut or sound-effects posts score high on showcase | Dropped by R5 | Correct under D2 and D3 |
| The model sees no images | A post whose meaning is only in the video frames is judged on words alone | Accepted. Transcripts cover most of it |

##### 13. Fields written to each post

| Field | Set on | Content |
|---|---|---|
| jev | every scored post | trade, lifestyle, growth, product_ad, and showcase, ugc_craft when pass 2 ran |
| rubric | every judged post | Rule id, R1 to R9 |
| niche | changed for R1 and drops | comp or off |
| niche_why | drops | "rubric Rn: reason" |

A backup of the pre-rubric file is written once to posts.pre_jev.json.

##### 14. Changelog

| Date | Version | Change | By |
|---|---|---|---|
| 9 Dec 2026 | 1 | Four Nouls (trade, lifestyle, growth, product_ad), thresholds 0.70/0.30, unsure keeps, failed call never drops | Claude, approved by user |
| 9 Dec 2026 | 1 | Competitor accounts split to comp, never judged | User |
| 9 Dec 2026 | 1 | Overrides: keep "Top 10 creators to study"; drop two e.l.f. GRWM portfolio posts | User |
| 9 Dec 2026 | 2 | Pass 2 added: showcase (drop) and ugc_craft (rescue), asked when trade < 0.70. Rules reordered to R1 to R9 as in section 4 | Claude |
| 9 Dec 2026 | 2 | Purpose anchored on 8x.social's five content pillars (brand case, creator pull, UGC culture, guru voice, manager voice) | User brief |
| 9 Dec 2026 | 2 | Gates G1 to G5 made blocking; G3 counts pass-2 pending | Claude |
