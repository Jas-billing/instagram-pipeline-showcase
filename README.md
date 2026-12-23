# Instagram Pipeline — autonomous content studio for character animation

A private tool that plans, generates, and publishes character-based 2D animation
posts and reels to **Instagram** and **YouTube Shorts** on a schedule — with a
human approval step before anything leaves the machine.

> **About this repository.** A public writeup of a private project. The source
> code and the system design are not published here.
>
> The screenshots show the real application, and every image and reel below is
> genuine output from it. The UI is loaded with a demo dataset rather than a
> live posting schedule, so the app is shown with its own work rather than with
> a live account's feed.

---

## What it produces

Posts and reels made end to end — concept, image, caption, hashtags, and for
reels a composed video with royalty-free music.

![Generated posts and reels](docs/output-images.png)

Every image above is the same character. Scene, framing, and lighting change
while the markings, the amber eyes, and the red neckerchief do not.

**Reels** are rendered 9:16 at 1080×1920:

<img src="docs/output-reel.gif" width="250" alt="Generated reel, 9:16">

---

## A character that stays itself

![Character reference set](docs/character-training-set.png)

Visual consistency here does not come from careful prompt wording. Each
character gets a model trained specifically for it, so every later post inherits
the character instead of describing it again. That is the difference between a
series and a pile of unrelated images.

---

## The review queue

Everything generated lands here and waits. Nothing publishes without an explicit
action — approval is the default state, not a setting you switch on.

![Review queue](docs/ui-queue.png)

## The content editor

One item opened for review: the concept, the caption, the hashtags, the platform
targets, and a per-item record of how long each step took. Images are edited in
place rather than regenerated.

![Content editor](docs/ui-content-editor.png)

## Dashboard

Pipeline state at a glance, with each platform's posting quota tracked and
enforced automatically rather than by you remembering it.

![Dashboard](docs/ui-dashboard.png)

## Observability

Every step is timed and recorded, with the real error text when something fails
and an errors-only view to find it.

![Pipeline logs](docs/ui-logs.png)

## Manual generation

The schedule drives the pipeline, but any post can be made by hand. Leave the
concept blank and it comes up with one.

![Create content](docs/ui-create.png)

---

## Use cases and run impact

This is a personal tool, so these are operating outcomes rather than measured
audience results.

| Use case | Impact |
|---|---|
| **Post consistently without producing every post** | Work shifts from *producing* to *reviewing*. Content is ready before you look at it, and a slot you ignore simply does not publish |
| **Keep a character visually consistent** | An entire run reads as one character in one art style |
| **Stay inside platform limits automatically** | Queue aggressively without risking a strike |
| **Never publish something unseen** | An autonomous pipeline that still cannot surprise you |
| **Research trends without scrolling** | Ideas grounded in what is working now, not in whatever you happened to see |
| **Fix a generation instead of discarding it** | A near-miss render is salvaged in place, with full undo history, instead of costing another generation |
| **Diagnose a failure in one place** | One page answers "why did that fail" |
| **Keep the disk from filling** | Generated media is cleaned up on its own |

---

*Built by [@Jas-billing](https://github.com/Jas-billing). Design details and a
walkthrough available on request.*
