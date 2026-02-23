---
title: "I Shipped 20 iOS Apps in 2 Weeks Using AI — Here's What Happened"
published: false
description: "How one developer used Claude Code to build a portfolio of 20 iOS apps, automate the entire App Store submission pipeline, and learn hard lessons from Apple rejections."
tags: ai, ios, swiftui, productivity
cover_image:
canonical_url:
---

# I Shipped 20 iOS Apps in 2 Weeks Using AI — Here's What Happened

![Banner: 20 app icons arranged in a grid](image_banner_url)

Two weeks ago, I had zero apps on the App Store. Today, I have 20 utility apps in review, 3 premium apps on TestFlight, and a QA checklist born from real rejection pain. All built by one person — well, one person and an AI agent that never sleeps.

This is the story of how I turned Claude Code into a one-person app factory, what went hilariously wrong, and what I'd do differently.

---

## 🧭 Why I Started: The "App Factory" Thesis

I'm a developer based in Seoul. Like many indie devs, I've been chasing the dream of passive income — the kind where you wake up to App Store sales notifications while sipping coffee.

But instead of building one "perfect" app and hoping it goes viral, I decided to test a different hypothesis:

> **What if I shipped a portfolio of 20+ simple utility apps, each monetized at $2.99, and let volume do the work?**

The math was seductive. If 20 apps each make $50/month, that's $1,000/month in mostly passive income. Not life-changing, but a start. And with AI coding tools reaching a tipping point in early 2026, the barrier to building apps had never been lower.

My tech stack was intentionally boring:
- **SwiftUI** (iOS 17+) — Apple's declarative UI framework
- **xcodegen** — generate Xcode projects from YAML, no more `.pbxproj` merge conflicts
- **Claude Code** — AI agent that writes, builds, tests, and submits

No backend. No server costs. Pure on-device apps. Each one a standalone, self-contained utility.

---

## 📅 The Timeline: 20 Apps in 10 Days

Here's how it actually went down, day by day.

### Day 1-2: The First App (Vocal Session)

I'm an amateur singer, so my first app was personal — **Vocal Session**, a vocal warmup timer with scale exercises and practice logging.

This was the slowest phase. I was figuring out the workflow: how to prompt Claude Code effectively, how to structure the project with xcodegen, how to handle code signing, and how to automate the build-to-submission pipeline.

By end of Day 2, Vocal Session was archived, uploaded to App Store Connect, and submitted for review. The entire app — UI, logic, localization in 7 languages, app icon — was written by AI. I reviewed, tested on my phone, and hit submit.

### Day 3-5: The First Wave (5 More Apps)

Once the pipeline was working, things accelerated fast. I built five more apps:

- **Brown Noise** — sleep and focus sound generator
- **SoundScape** — ambient sound mixer with nature sounds
- **Simple Interval Timer** — HIIT/Tabata workout timer
- **dB Sound Meter** — decibel noise level detector
- **Focus Treats** — Pomodoro timer where a cat eats treats when you focus

Each app took roughly 3-4 hours from idea to App Store submission. The pattern was always the same:

1. Define the app in a YAML spec (name, features, screens, IAP)
2. Claude Code generates the entire project
3. Build, test on simulator and device
4. Fix issues, localize to 7 languages
5. Archive, upload, submit

### Day 5-7: FilmBox, GrassDay + Polish

Two more creative apps joined the roster:

- **FilmBox** — vintage film camera with analog filters and light leaks
- **GrassDay** — GitHub-style contribution heatmap for habit tracking

This phase also included heavy localization work. Every app needed to support 7 languages: English, Korean, Japanese, German, Spanish, Portuguese (Brazil), and French. That's roughly 80% of global App Store purchasing power.

Claude Code handled all translations, but I spot-checked Korean and English. The Japanese and German translations? I trusted the AI and shipped. (More on whether that was wise later.)

### Day 7-9: Wave 2 — Nine Apps in 48 Hours

This is where it got intense. Armed with a refined pipeline, I built **nine apps in two days**:

| App | What It Does |
|-----|-------------|
| Breath Flow | Guided breathing exercises (4-7-8, box breathing) |
| Baby Hush | White noise and lullabies for babies |
| FastBite | Intermittent fasting timer (16:8, OMAD) |
| Sip Reminder | Water intake tracker with notifications |
| PackMate | Travel packing checklist |
| Day Three | 3-line daily journal |
| SplitEasy | Bill splitter and tip calculator |
| Tappy Counter | Tally counter with widgets |
| Days Until | Event countdown and D-Day tracker |

At this point, the "agent team" pattern was fully operational. I'll explain the workflow in detail below, but the key insight was: **AI doesn't just write code. It localizes, generates screenshots, configures metadata, runs QA checks, and prepares submissions.**

### Day 9-10: Premium Apps (SafeBite & FoodScore)

The utility apps were the volume play. But I also wanted to test a premium tier:

- **SafeBite** — allergy scanner that reads barcodes and ingredient labels
- **FoodScore** — nutrition score checker using Nutri-Score and NOVA ratings

These used barcode scanning, the Open Food Facts API, and more sophisticated UI. They're priced at $4.99/month subscription, targeting health-conscious users who need these tools daily.

### Day 10-12: PetLog — Going Premium in a Different Direction

After the food/health apps, I wanted to explore another premium niche: pet care.

**PetLog** is a pet health diary built specifically for pet owners who want to stay on top of their animals' wellbeing. The differentiator was Korean vaccination schedule presets — a localization detail that immediately made it useful for a specific underserved market.

Features:
- Vaccination tracking with Korean standard presets (강아지/고양이 접종 스케줄)
- Vet cost tracking with monthly/yearly expense summaries
- Daily care log with photo diary and mood tags
- Weight trend charts and health milestones

Like SafeBite and FoodScore, PetLog is subscription-based at $4.99/month. The logic is the same: pet owners who actively manage their pet's health have high willingness to pay for a tool that actually fits their workflow.

### Final Count

| Metric | Number |
|--------|--------|
| Total apps built | 20 |
| Languages per app | 7 |
| Estimated Swift files | ~500 |
| Apps in App Store review | 8 (Wave 1) |
| Apps ready for submission | 9 (Wave 2) |
| Premium apps on TestFlight | 3 |
| Revenue so far | $0 |

Yes, that last line is real. More on that later.

---

## 📱 The Full App List

Here's every app in the portfolio:

| # | App | Category | One-Line Description |
|---|-----|----------|---------------------|
| 001 | Vocal Session | Music | Vocal warmup timer with scale exercises |
| 002 | Focus Treats | Productivity | Pomodoro timer — focus and feed a cute cat |
| 003 | dB Sound Meter | Utilities | Real-time decibel noise level detector |
| 004 | Interval Timer | Health & Fitness | HIIT, Tabata, and circuit workout timer |
| 005 | Brown Noise | Health & Fitness | Brown/white/pink noise for sleep and focus |
| 006 | SoundScape | Health & Fitness | Ambient sound mixer with nature layers |
| 007 | FilmBox | Photo & Video | Vintage film camera with analog filters |
| 008 | GrassDay | Productivity | GitHub-style heatmap habit tracker |
| 009 | Breath Flow | Health & Fitness | Guided breathing exercises for calm |
| 010 | Baby Hush | Lifestyle | White noise and lullabies for babies |
| 011 | FastBite | Health & Fitness | Intermittent fasting tracker (16:8, OMAD) |
| 012 | Sip Reminder | Health & Fitness | Water intake tracker with reminders |
| 013 | PackMate | Travel | Packing checklist for trips |
| 014 | Day Three | Lifestyle | Quick 3-line daily journal |
| 015 | SplitEasy | Finance | Bill splitter and tip calculator |
| 016 | Tappy Counter | Utilities | Simple tally counter with widgets |
| 017 | Days Until | Utilities | Event countdown and D-Day tracker |
| 018 | SafeBite | Health & Fitness | Allergy scanner (barcode + ingredients) |
| 019 | FoodScore | Health & Fitness | Nutrition score checker (Nutri-Score, NOVA) |
| 020 | PetLog | Lifestyle | Pet health diary with vaccinations, vet costs, and daily care |

---

## 🤖 The AI Development Workflow

This is probably what you came here for. Let me explain how Claude Code actually works as a one-person development team.

### The "Agent Team" Pattern

I don't just ask AI to "write an app." I orchestrate a team of specialized AI agents:

```
[Idea] → [Research Agent] → [Task Breakdown] → [Build Team] → [QA Agent] → [Submitter Agent]
```

Each "agent" is a Claude Code instance with a specific role:

- **Skeleton Builder** — generates the project structure, xcodegen YAML, and base code
- **Engine Builder** — implements core logic (timers, audio, sensors, etc.)
- **UI Builder** — creates SwiftUI views, animations, theming
- **Localizer** — translates all strings into 7 languages
- **QA Agent** — runs through a rejection-learned checklist (more on this below)
- **Submitter** — archives, exports IPA, uploads to App Store Connect, sets metadata

These agents run in parallel when possible. While the UI agent is building screens, the localizer is already translating strings from the skeleton.

### What a Prompt Actually Looks Like

Here's a simplified version of what I give the build agent:

```
Build app-012-sip-reminder:
- Water intake tracker
- Daily goal: 8 glasses (customizable)
- Notification reminders every 2 hours
- Simple animation when logging a glass
- Weekly/monthly history chart
- IAP: Premium $2.99 (custom reminders, detailed stats)
- 7 languages: en/ko/ja/de/es/pt-BR/fr
- Use xcodegen, SwiftUI, SwiftData
```

From this, Claude Code generates the entire project: 15-20 Swift files, `Localizable.strings` for each language, a `project.yml` for xcodegen, an `ExportOptions.plist`, and even the App Store metadata (title, subtitle, description, keywords).

### The Build Pipeline

```bash
# Generate Xcode project from YAML
xcodegen generate

# Build and archive
xcodebuild -project App.xcodeproj -scheme App \
  -sdk iphoneos -configuration Release \
  archive -archivePath ./build/App.xcarchive \
  -allowProvisioningUpdates

# Export IPA
xcodebuild -exportArchive \
  -archivePath ./build/App.xcarchive \
  -exportPath ./build \
  -exportOptionsPlist ExportOptions.plist

# Upload to App Store Connect
xcrun altool --upload-app \
  -f ./build/App.ipa -t ios \
  --apiKey $API_KEY --apiIssuer $ISSUER_ID
```

This entire pipeline is automated. The submitter agent runs it end to end.

---

## 💀 Failures and Lessons (The Honest Part)

This is the section I wish I'd read before starting. Every lesson here cost me time, rejections, or both.

### 1. Dead URL = Apple Removes Your Apps

I registered a custom domain (`slvis.app`) for support and privacy pages. Then the domain expired. Apple didn't just reject new submissions — **they removed 3 already-published apps from the store.**

I scrambled to migrate all URLs to GitHub Pages (`bartkim0426.github.io/slvis-apps/`), then wrote a script to audit all 20 apps for dead links.

> **Lesson**: Use a URL you control permanently. GitHub Pages is free and reliable. Never let a support URL die.

### 2. IAP Infinite Loading = Instant Rejection

My Brown Noise and SoundScape apps used StoreKit's `Product.products()` to load in-app purchases. When the call failed (which happens in sandbox, on first launch, or with network issues), the app showed... nothing. Just an infinite loading spinner.

Apple rejected both apps under Guideline 2.1: "App doesn't function as expected."

The fix was straightforward but critical:
- Add a **10-second timeout** to IAP loading
- Show an **error message** with a **Retry button** on failure
- Ensure the app's **core features work without IAP** (graceful degradation)

> **Lesson**: Never assume StoreKit calls will succeed. Always build timeout, error UI, and retry into your paywall.

### 3. App Icon Alpha Channel = Upload Failure

My first few uploads failed because the app icons had an alpha channel (transparency). The App Store requires icons with **no transparency** — they must be opaque PNGs.

A tiny thing that blocked the entire pipeline until I figured it out.

> **Lesson**: Export app icons as PNG with no alpha channel. Flatten the background to solid color.

### 4. Info.plist Version Hardcoding

I hardcoded version numbers in `Info.plist` instead of using the `$(MARKETING_VERSION)` variable. This meant when I tried to bump the version via xcodebuild flags, the build ignored my override and used the old hardcoded value.

Result: I uploaded a "new" build that App Store Connect rejected because the version number hadn't actually changed.

> **Lesson**: Always use `$(MARKETING_VERSION)` and `$(CURRENT_PROJECT_VERSION)` in Info.plist. Never hardcode.

### 5. App Privacy Can't Be Set via API

I built an entire automation pipeline using the App Store Connect API. Metadata? Automated. Screenshots? Automated. But when it came to **App Privacy** declarations, Apple requires you to do it through the web UI. Manually. For each app.

20 apps x manual privacy settings = a very tedious afternoon.

> **Lesson**: Some ASC tasks can only be done in the web UI. Plan for manual steps in your pipeline.

### 6. First IAP Must Be Created in Web UI

Similarly, the first in-app purchase for each app can only be created through the App Store Connect website. The API can manage existing IAPs, but creating the initial one requires the web interface.

I learned this after my automation script failed silently, and I spent an hour debugging.

> **Lesson**: Create the first IAP manually, then automate subsequent ones.

### 7. The 4.3 Spam Risk

Apple's Guideline 4.3 (Spam) warns against submitting multiple apps that are too similar. With 20 utility apps, I was walking a fine line.

My mitigation strategy:
- **Submit in waves** (8 first, then 9 later) instead of all at once
- Ensure each app has a **distinct UI, icon, and purpose**
- Avoid code-level copy-paste — each app was generated fresh
- Different categories where possible

As of writing, the first 8 are in review. I'm waiting to see if any get flagged before submitting Wave 2.

> **Lesson**: If you're building a portfolio, space out submissions and make each app genuinely distinct.

---

## 💰 Revenue Strategy (And the Honest Truth)

Let me be upfront: **I've made $0 so far.**

All 17 utility apps are still in review. The 3 premium apps are in TestFlight. No app is live on the store yet.

Here's the revenue model I'm betting on:

### Utility Apps (17 apps)
- **Free download** with core features
- **One-time IAP: $2.99** for premium features
- Target: $50-200/month per app from long-tail ASO

### Premium Apps (3 apps)
- **Subscription: $4.99/month** or **$34.99/year** or **$59.99 lifetime**
- SafeBite, FoodScore, and PetLog each target a specific niche with high intent
  - **SafeBite** — allergy scanner for people with food allergies or intolerances
  - **FoodScore** — nutrition tracker for health-conscious eaters
  - **PetLog** — pet health diary for owners who actively manage their pet's care
- Higher willingness to pay, lower volume

### Digital Products
- **SwiftUI Starter Kit: $19.99** — the template and patterns I used to build all 20 apps, packaged for other developers
- Available on [Gumroad][GUMROAD_LINK]

### Realistic Expectations

I'm not delusional. Most of these apps will probably make close to nothing without marketing. The App Store has 2 million apps. Discoverability is brutal.

But that's the point of the portfolio approach: you don't need every app to succeed. If 3 out of 20 find an audience, the project is profitable. And with ASO optimization (keyword research, subtitle tuning, screenshot A/B testing), each app gets slightly more discoverable over time.

---

## 🎓 Five Things I Learned

### 1. AI Does Way More Than Write Code

The biggest surprise wasn't AI writing Swift code — I expected that. It was everything else:
- **Localization**: 7 languages per app, instant translation
- **ASO research**: keyword analysis, competitor research, pricing recommendations
- **QA automation**: running through a checklist of known rejection reasons
- **Metadata**: generating App Store descriptions, keywords, and screenshots
- **Build pipeline**: archiving, exporting, uploading — all automated

Claude Code wasn't just my developer. It was my QA team, localization agency, ASO consultant, and DevOps engineer.

### 2. Volume Is Possible, but Marketing Is Everything

Building 20 apps is the easy part. Getting anyone to download them is the hard part.

Without marketing, ASO, or an existing audience, most apps will sit at 0 downloads indefinitely. I'm planning to invest heavily in ASO (I already did deep keyword research for all 20 apps) and content marketing (this blog post is part of that strategy).

### 3. Real Rejections Are the Best Teacher

I built a QA checklist that started empty and now has 30+ items — every single one learned from an actual Apple rejection. Here are the categories:

- **IAP/StoreKit**: timeout handling, error UI, restore purchases, review screenshots
- **URLs/Metadata**: support URL validation, dead domain detection
- **Permissions**: usage descriptions, denial handling, re-request UI
- **Build/Version**: no hardcoded versions, ExportOptions.plist presence
- **UI**: no crashes, iPad support, dark mode, all buttons responsive

This checklist is now the single most valuable artifact in my project. Every new app gets QA'd against it before submission.

### 4. Infrastructure Is the Speed Multiplier

The reason I could build 9 apps in 48 hours (Wave 2) wasn't because the apps got simpler. It was because the infrastructure was mature:

- **xcodegen templates** — project setup in seconds
- **Reusable StoreManager** — IAP with timeout, error handling, and retry baked in
- **Localization pipeline** — 7-language translation in one agent pass
- **QA checklist** — automated pre-submission validation
- **Build scripts** — one command from code to App Store

Day 1 apps took 8 hours each. Day 9 apps took 2 hours each. That's infrastructure compounding.

### 5. One Premium App Might Beat Ten Utility Apps

Here's a counterintuitive realization: after building 17 utility apps, I suspect **SafeBite** (the allergy scanner) alone might generate more revenue than all 17 combined.

Why? Because:
- People with food allergies **need** this app. It's not nice-to-have, it's essential.
- Subscription willingness is much higher for health/safety tools.
- The market is smaller but the intent is stronger.
- Average revenue per user is 10-20x higher than a $2.99 one-time purchase.

If I were starting over, I might build 3 premium niche apps instead of 17 utility apps. But then again, I wouldn't have learned all these lessons without the volume experiment.

---

## 🛠 The Stack, If You Want to Replicate This

For developers who want to try something similar:

| Layer | Tool |
|-------|------|
| Language | Swift 5.9+ / SwiftUI |
| Project Generation | xcodegen (YAML-based) |
| Data Persistence | SwiftData |
| IAP | StoreKit 2 |
| AI Agent | Claude Code (orchestrator + builder agents) |
| Build | xcodebuild CLI |
| Upload | xcrun altool |
| API | App Store Connect API (REST) |
| CI/CD | Shell scripts (no GitHub Actions needed for solo dev) |
| Hosting | GitHub Pages (support/privacy URLs) |

I'm packaging this into a **SwiftUI Starter Kit** — the project template, StoreManager with proper error handling, localization setup, xcodegen config, and build scripts. Everything you need to go from idea to App Store in hours instead of weeks.

**[Get the SwiftUI Starter Kit on Gumroad][GUMROAD_LINK]**

---

## 🔮 What's Next

I'm writing this on Day 14. Here's what the next two weeks look like:

1. **Review results** — 8 apps are in Apple's review queue right now. I'll share the approval (or rejection) rate.
2. **Wave 2 submission** — 9 more apps go to review once the first wave clears.
3. **ASO optimization** — I've done deep keyword research for all 20 apps. Time to apply it: titles, subtitles, and keywords.
4. **Marketing experiment** — this blog post, Twitter threads, and maybe a ProductHunt launch for SafeBite.
5. **Revenue tracking** — I'll share actual numbers. Downloads, conversions, IAP revenue. The good and the ugly.

I'll write a follow-up post in 2-4 weeks with real data. Subscribe to get notified:

**[Follow my journey on Twitter/X][NEWSLETTER_LINK]**

---

## 🏁 The Bottom Line

Here's what I believe after this experiment:

**The barrier to building apps has effectively collapsed.** With AI coding agents, a solo developer can now do what previously required a small team. The bottleneck has shifted entirely from *building* to *distribution and marketing*.

But "easy to build" doesn't mean "easy to succeed." The App Store is a crowded marketplace, and without thoughtful positioning, ASO, and genuine user value, even 100 apps won't generate meaningful revenue.

My approach — ship fast, learn from rejections, iterate on infrastructure — got 20 apps built in 10 days. Whether it generates $0 or $10,000 in the next 3 months will depend on execution after launch, not the launch itself.

> **Ship imperfect. Learn from rejections. Build the infrastructure. Let volume compound.**

If you made it this far, thanks for reading. I'll be back with numbers.

---

*Have questions? Drop them in the comments. I'll answer everything — the technical stuff, the business strategy, and the honest financials once I have them.*

*If you want the tools I used, check out the [SwiftUI Starter Kit][GUMROAD_LINK] — it's every pattern and template from this experiment, packaged for you.*

---

**Tags**: `#ai` `#ios-development` `#swiftui` `#indie-developer` `#claude-code` `#app-store` `#side-project` `#passive-income` `#ship-fast`

[GUMROAD_LINK]: https://gumroad.com/placeholder
[NEWSLETTER_LINK]: https://twitter.com/placeholder
