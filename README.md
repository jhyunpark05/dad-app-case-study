# Dad app: a product case study

A phone app where new and expecting dads can ask a question and get a good answer quickly, from dads who have been there.

**Status:** early prototype, December 2026. No real users yet. "Dad app" is a working name.

**About this project:** a side project I'm doing for fun. It isn't monetized. I set the direction, made the product decisions and directed AI tools to do the research and build.

![Three prototype screens: the welcome screen with a street of lit houses at night, the choice between a crew from your state or from anywhere, and the All dads question feed](images/main-screens.png)

*Screens from the clickable prototype. All people, posts and counts are made up.*

## The problem

When I became a dad, I had constant questions and only a few friends to ask. I felt bad asking the same people again and again, and some things were hard to raise with anyone I knew.

## What the research said

- **Dads go online for support in hard times.** In a [study of 949 r/Daddit threads](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6715057/), "Struggles" was the largest topic: 29% of threads and 49% of replies.
- **Matching by the baby's age matters.** In a [survey of 68 fathers](https://pmc.ncbi.nlm.nih.gov/articles/PMC10463090), 85% said having children of similar ages was important when connecting with other dads.
- **A dads-only space isn't a sure thing.** In that same survey, only 34% wanted a father-only network.
- **Dad apps already exist.** The idea alone isn't an advantage, so I narrowed the audience to dads who are expecting or have a baby under one.

This is desk research. I haven't tested demand with real dads yet.

## Key decisions

| Decision | Why | What it costs |
|---|---|---|
| Text-only chat first | Protects children's privacy | Less personal than sharing photos |
| An open feed plus small private crews | A dad can get a quick answer from anyone and talk more personally with a few | Two spaces to keep active |
| Useful without posting | Many dads only want to read, so guides and one-tap responses matter as much as chat | Readers don't create answers |
| General information, never medical advice | Wrong advice could hurt someone | Guides wait for a clinician's review |

![Three prototype screens: a crew chat in day mode, the same chat in night mode, and the settings screen with options to hide your name and pause baby updates](images/crew-and-settings.png)

*Night mode is for 3 a.m. questions. "Pause baby updates" is for a loss, or whenever a dad needs a break.*

## How I used AI

- **Claude** gathered and summarized research, drafted the product brief and built the clickable prototype. I reviewed the work and made the decisions.
- **Lovable** built the first version of the phone app from that brief.
- **My rules for both:** name the source of every health fact, never invent members or activity for real users, and publish nothing without my approval.

## Where it stands

**Built:** a clickable prototype of the full idea, and a first phone app version with the welcome flow, five tabs, reading guides and a "When to call" screen.

**Tested:** a walk-through on iPhone and Android simulators, run by the AI tool, led to five fixes. One was a sign-up switch that needed two taps on Android. A day and night setting problem on Android is still open.

**Not built yet:** accounts, live chat, posting, reporting and blocking.

## What I'd measure

- **Main measure:** questions that get their first reply from another dad each week
- **Speed:** first reply within an hour in the daytime
- **Quiet dads:** whether those who never post still come back in week two

## What's next

1. Test demand with a landing page and a short form.
2. Build accounts and chat using made-up test accounts, and prove one dad can't see another's private details.
3. Before any real dad joins, get an outside security review, a lawyer's check and a clinician's review of the guides.

---

The app's code is private because it will handle sensitive conversations. I'm happy to walk through it live.

© 2026 Jay Park. All rights reserved.
