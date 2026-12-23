# Goldenmayhem studio: handover for a new Claude chat

Made 23 Dec 2026 from the repo `goldenmayhem101/LinkScribe`, branch `claude/android-3d-shooter-game-3cin11`
(latest commit "Update CLAUDE.md", 25 Nov 2026).

## Honest summary of the chat this came from
That chat did NOT build anything. Claude only read CLAUDE.md and ludora-dice/HANDOFF.md, and found the
"[WRITE YOUR NEW PROJECT HERE]" placeholder was never filled in. No code, art or store text was made, nothing was
pushed. So this bundle = the full, up-to-date state of ALL your projects as saved in the repo.
Everything real lives in the repo; this bundle is a copy so you can hand it over.

## What to do in the new chat
1. Best: connect the new chat to the repo (GitHub: goldenmayhem101/LinkScribe, branch above) and paste the prompt below.
2. If the new chat can't see GitHub: upload the whole `files/` folder (or the zip) and paste the same prompt.

## PASTE THIS INTO THE NEW CHAT
> I'm Goldenmayhem, a solo game studio owner (not a programmer). My games live in my GitHub repo `goldenmayhem101/LinkScribe`, branch `claude/android-3d-shooter-game-3cin11`. Read `CLAUDE.md` first, then the HANDOFF.md for the project I name. They hold my rules, how I like to work, and the state of my games. Today I want to work on: **[WRITE THE TASK HERE]**. Talk to me in plain language. If my message has a question in it, answer it first before you start any work. Show me a preview before you build anything into a game, and don't build until I say go. Push only to my branch above and never open a pull request unless I ask.

## My projects (one line each)
| Project | Status | Read |
|---|---|---|
| Ludo Mayhem (was Ludora), live on Google Play, package com.goldenmayhem.ludoradice | 1.11 (versionCode 13) in Play review. 1.12 (versionCode 14) PLAN waiting for your "go" | files/ludora-dice/HANDOFF.md (sections 11 = where we left off) |
| Moonhop (second live game) | 1.2 (versionCode 4) ready: you rebuild, sign, upload | HANDOFF section 9 + 11B |
| Tiltrix Mayhem | 1.0 built, not published: needs AdMob ids, new upload key, store text | HANDOFF section 11A |
| Monkey Mayhem (Godot, landscape) | Items 1-3 built, item 4 partly; next Gorilla Mayhem | files/monkey-mayhem/HANDOFF.md |
| Gloamwood (Godot platformer) | see its handoff | files/gloamwood/HANDOFF.md |

## Open to-do list (from the handoffs)
- Ludo Mayhem 1.12 (needs your "go"): "Rate us" button does nothing (open the Play Store page instead, remove the duplicate button); wrong "Couldn't sign in" message for Google Play save (show the real error; likely a Play Console setup issue, not code).
- Ludo Mayhem: about 85 store-listing languages still show the old name; looks-only in-app purchases idea; paid server; Frost Queen animation.
- Tiltrix: AdMob units, upload key, store listing, content rating, data safety.
- Moonhop: it shows between-game interstitial ads, which breaks your rewarded-only rule. Decide whether to change.
- Monkey Mayhem: grab/throw, visitor AI, missions, shop, Android export.

## Your rules in short (full text in files/CLAUDE.md)
- Plain language; preview first; build only on your "go"; answer questions first.
- Never put keystores, passwords or tokens in files or chat. You sign and upload builds yourself.
- Studio email: goldenmayhem.games@gmail.com (never your personal email in public places).
- Ads: rewarded videos only, no pop-ups. No in-app purchases, except Ludo Mayhem looks-only.
- All art and names fully original. Art comes from ChatGPT batch prompts (format in CLAUDE.md).
- Never reuse a versionCode (Ludo Mayhem's last used: 13; next 14).
- The repo is PUBLIC: never upload .jks keys, passwords, local.properties, or the Moonhop/Tiltrix gradle.properties.

## What is NOT in this bundle (only on your computer)
Your Android Studio projects (C:\Goldenmayhem\...), keystores, gradle.properties with AdMob ids, the built APK/AAB files,
and the privacy-policy pages on claude.ai (links are in the handoffs). Claude chats can't see those unless you
share them.
