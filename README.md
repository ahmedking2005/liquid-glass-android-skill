# Liquid Glass on Android — an AI agent skill

A reusable skill that teaches an AI coding agent how to apply Apple's **Liquid Glass** design language (iOS 26) to **Android** apps, with real refraction, interactive glass controls and safe fallbacks.

It is not a library and it does not run on its own. It is a playbook: give it to an AI agent that can read files and write code, ask for an app or a redesign, and the agent follows the skill to build the theme the right way.

## How to use it

1. Copy this folder into your agent's skills directory (for example `~/workspace/custom-skills/liquid_glass_android/`, or the skills folder of the agent you use).
2. Ask your agent for an Android app or a UI redesign with a Liquid Glass look.
3. The agent reads `SKILL.md`, follows the method, and uses `references/liquid-glass-on-android.md` for the full spec, code recipes and verification checklist.

With a plain chat assistant that has no skills system, attach `SKILL.md` to the conversation and it will follow it for that conversation.

## What is inside

- `SKILL.md` — the method: the material rules, the variants, the design tokens, Compose/Views/Flutter implementation routes, motion, fallbacks and verification.
- `skill.yaml` — the skill descriptor (name, title, description, category).
- `references/liquid-glass-on-android.md` — the deep reference: what Liquid Glass is, how every iOS 26 component behaves, the Backdrop library recipe with code, the per-API-level fallback matrix and a verification checklist.

## The short version of the method

- Liquid Glass is a material, not a blur: refraction, specular highlights, adaptive tint, morphing shapes and touch reactions.
- Glass belongs only to the floating navigation and control layer, never to content.
- On Android, Jetpack Compose gets the real material through the open source [Backdrop](https://github.com/Kyant0/AndroidLiquidGlass) library (`io.github.kyant0:backdrop`). Backdrop blur needs API 31 and lens refraction needs API 33, with an opaque fallback below that.
- `Modifier.blur` can never make glass, because it blurs the component's own content instead of the background behind it.

## Sources

- Apple, [Liquid Glass documentation](https://developer.apple.com/documentation/technologyoverviews/liquid-glass)
- Kyant0, [AndroidLiquidGlass on GitHub](https://github.com/Kyant0/AndroidLiquidGlass)
- Wikipedia, [Liquid Glass](https://en.wikipedia.org/wiki/Liquid_Glass)
