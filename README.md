![Grill me](cover.png)

# Grill me

**A Claude skill that asks you the right questions before anything gets made, so the work doesn't come back three times.**

> 💬 **One question at a time, each with a suggested answer.** Most of the time you just say yes.

---

## The problem

You give AI a short brief and it starts making things straight away. It fills every gap with a guess, and the guesses are generic. You only find out what it assumed once the work is in front of you, which is when changes cost the most.

So you go back and forth. *"Not sure about that." "What if it was more…" "No, I want it to feel…"* Each round you're working out what you actually wanted, one correction at a time, because nobody asked at the start.

When I looked back through my own AI chats, the long loops were never about fixes like a typo or a button on the wrong side. They were always about **direction**: the idea, the look, the feel. Those are exactly the things a good question up front would have settled.

## What it does

The skill flips the chat. Instead of you prompting and the AI guessing, it interviews you:

1. **Looks things up first.** It checks your files and notes, and never asks what it could find itself.
2. **Asks one question at a time,** each with a suggested answer and a one-line reason. You say yes, no or tweak it.
3. **Asks for a picture early** on visual work: *"Show me one that feels right and one that feels wrong."* One reference settles more than five questions about words.
4. **Pushes back** if an answer contradicts an earlier one, and digs into vague words like "premium" or "make it pop".
5. **Asks how you'll know it worked:** a number, a reaction, a sign-off.
6. **Checks in after 8 questions.** Most briefs are sorted in five to eight.
7. **Ends with a short summary:** what's decided, what's still open and who needs to answer it, and the next step.

### It knows when to step in

You can start it any time by saying *"grill me"*. It also offers itself, in one line and never forced, in two moments:

- **At the start of an open brief:** you ask for something new and haven't said what the idea is or how it should look.
- **When the chat goes in circles:** two corrections in a row are about direction ("not sure about this", "what if…") rather than a fix. It offers three quick questions, then carries on.

It doesn't offer for fixes. If the headline's misspelt, it just fixes it.

## Example: a video concept for a pitch

**Before**, from a real job of mine, without the skill. The ask was *"make a reel like this trending one, but for my client's product, for a pitch"*. Then it went round in circles:

> *"Not sure about it. I don't know if people will get the idea."*
> *"I want it to look like filmed content, not an ad with an end card."*
> *"I want it to look handmade, or made digitally, but not AI."*

**After**, with the skill (from a blind test on the same brief). It asked eight questions, one at a time:

1. What does the pitch need to win? *(One social reel.)*
2. Show me one reel that feels right, and one that feels wrong. *(Phone-filmed: right. Slick end card and logo: wrong.)*
3. Do we see the product being used? *(Yes.)*
4. Shall we show the key ingredient as an everyday thing in the room, not a big hero visual? *(Yes, which also solves "will people get it?")*
5. What AI giveaway do you most want to avoid? *(Hands, and skin that's too perfect.)*
6. Can you send a clear photo of the real packaging? *(So every letter on the label can be checked.)*
7. What are you bringing to the pitch: a finished reel, or a storyboard plus a short clip? *(Storyboard plus clip.)*
8. Who in the meeting decides? *(The founder, so open with the idea, then play the clip.)*

Then it summed up:

> **Decided:** one phone-filmed reel, no end card · the product shown in use · the ingredient as part of the room, named in on-screen text · made with AI but mustn't look it · **test: would someone think you filmed it yourself?** · 5–6 storyboard stills plus one 10–15 second clip
> **Still open:** the pitch date · budget for paid generation
> **Next step:** a one-line storyboard per beat, then one test still to approve before anything paid runs.

Every point I'd corrected three times in the first chat was settled before anything was made.

## How to install

You don't need to be technical.

**In the Claude app (claude.ai or desktop):**
1. Download this repo: click the green **Code** button, then **Download ZIP**.
2. In Claude, go to **Settings → Capabilities → Skills** and upload the `grill-me` folder (zipped).
3. Start a chat with your idea and say: *"Grill me on this."*

**In Claude Code:** copy the `grill-me` folder into `~/.claude/skills/`.

## Who it's for

**In-house brand, marketing and content teams.** Use it before anything gets made:
- **Before a kick-off,** so everyone starts with the same picture.
- **When the team can't agree on the idea,** to find out what people actually want.
- **When feedback keeps going round in circles,** to stop and settle the direction.

**It also works for** freelancers and creatives shaping a pitch or concept, and for planning code or a product, like the original.

## Limits

- **It asks. It doesn't decide.** The summary is only as good as your answers. If everything is "not sure", it'll tell you that's the real problem.
- **It's overkill for small jobs.** For "make the logo bigger", just ask.
- **It can't read the room.** It only knows your stakeholders and office politics if you tell it.
- **It offers, it never forces.** Say "skip" at any point.

## Roadmap

- [ ] **Several stakeholders:** ask two people the same questions and show where their answers clash, before the work starts.
- [ ] **Pair with a brief writer:** hand the summary straight to a design-brief skill (coming soon) to turn it into a brief a designer can work from.

## Credit

Inspired by [Matt Pocock's grill-me](https://github.com/mattpocock/skills) (MIT licence). This version is rewritten for creative and in-house teams, with its own triggers, reference-first questions and an 8-question check-in. See `THIRD-PARTY-NOTICES.md`.

---

Made by [Kim Lee](https://kimmlee.com), an AI creative who builds tools for brand and creative teams.
