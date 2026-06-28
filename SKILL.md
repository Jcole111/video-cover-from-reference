---
name: video-cover-from-reference
description: Use when the user wants to recreate a high-performing cover style from a reference image, or reuse a previously recorded cover style, and generate a new video cover from copy, outline, transcript, or topic notes.
---

# Video Cover From Reference

## Overview

This skill turns `reference cover + content topic` into a new publishable cover image.

The workflow always branches first:

1. If the user provides a new reference cover image, replicate that style first.
2. If the user does not provide a new reference cover image, reuse a recorded historical style.

Do not skip that decision.

## First-Time Setup

Before the first real generation, make sure these files exist and are user-configured:

- `assets/avatar/face-reference-closeup.png`
- `assets/avatar/body-reference-halfbody.png`
- `references/avatar-profile.md`

If any of them are missing, ask the user to upload the two avatar images and complete `references/avatar-profile.md` first.

Historical style reuse also depends on:

- `references/style-library.md`
- `references/replication-records/`
- `assets/reference-covers/`

If the user asks to reuse an old style but these records are still empty, tell them there is no reusable style history yet and ask for a fresh reference cover image instead.

## Avatar Rule

When the cover should include a person, default to the user's configured avatar.

Use:

- `assets/avatar/body-reference-halfbody.png` for body proportion, outfit silhouette, and camera distance
- `assets/avatar/face-reference-closeup.png` for facial features, hair, skin tone, and overall likeness
- `references/avatar-profile.md` for written constraints and update history

Do not replace the user with a random face unless they explicitly ask for a different person.

## Routing Rule

### Path A: New Reference Cover Provided

1. Save the new reference cover into `assets/reference-covers/`
2. Deconstruct the reference cover
3. Draft the replication prompt for this run
4. Produce 5 title candidates
5. Let the user choose a title, unless they explicitly ask you to choose
6. Generate the cover
7. Record the full replication into `references/replication-records/`
8. If the result is stable and reusable, add it to `references/style-library.md`

### Path B: Reuse Historical Style

1. Read `references/style-library.md`
2. Find the linked replication record
3. Read the record's reference image, analysis prompt, and final generation prompt
4. Show the user the available style names
5. Produce 5 title candidates for the new topic
6. Let the user choose one title
7. Generate the new cover by preserving the stored style logic and only replacing the topic-level content

Do not reuse an old style from memory alone. Always go through the stored record.

## Core Workflow

### 1. Reduce the task to one hook

Internally answer:

- What is the single strongest idea from the content?
- What is the visual hook that made the reference cover stop the scroll?
- What must stay, and what must be replaced?

The cover is not a summary. It is a click trigger.

### 2. Deconstruct the reference

Always identify:

- composition
- title hierarchy
- hook mechanism
- subject layout
- background logic
- color logic
- depth and layering
- first attention anchor

Reuse the structure, not the original wording, watermark, brand, or real identity.

### 3. Draft the replication prompt

If a new reference image is provided, write a reusable draft prompt that captures:

- what composition to keep
- title placement and hierarchy
- color direction
- avatar position and shot type
- background logic
- supporting elements
- what topic content is being replaced this time

This draft becomes part of the record.

### 4. Propose 5 title candidates

Always propose 5 short, distinct title candidates before generating the image.

Rules:

- optimize for value, conflict, result, warning, or misconception
- keep them short enough to read on a thumbnail
- avoid near-duplicate phrasing
- prefer clarity over cleverness

Only auto-pick one when the user explicitly asks you to choose.

### 5. Generate the image

Use `imagegen`.

Generation rules:

- include the final selected title exactly
- if a historical style is selected, preserve its stored style parameters first
- if a person is needed, use the configured avatar first
- make text large, sparse, and high-contrast
- keep one dominant focus and at most one supporting cluster
- keep the layout readable at thumbnail size

### 6. Review once

After generation, check:

- title legibility
- fidelity to the selected hook
- whether the right avatar was used
- whether the image still works at thumbnail size
- whether there are text glitches, face glitches, or clutter

If it fails, do one targeted iteration only:

- shorten title
- enlarge text
- simplify background
- reduce props
- tighten focal area

### 7. Record the run

For every successful reference-based replication, save:

1. the reference image
2. the 5 title candidates
3. the selected title
4. the reference analysis prompt
5. the structure summary
6. the final generation prompt
7. the main and accent colors
8. whether the avatar was used
9. whether this style is stable enough to add into the style library

## Output Format

Before generation, default output:

- 5 title candidates
- one-sentence recommendation

After generation, default output:

- final chosen title
- what style source was used
- whether another iteration is recommended

If the user asks for prompt only, return:

- final title
- 5 title candidates
- final generation prompt

## References

- `references/avatar-profile.md`
- `references/style-library.md`
- `references/replication-records/`
