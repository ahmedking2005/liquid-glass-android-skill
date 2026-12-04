# Liquid Glass on Android

## Know the material before you build it

- Treat Liquid Glass as a material and not a colour or a blur filter because Apple defines it by behaviour, and a flat translucent panel with a Gaussian blur reads as a counterfeit.

- Build the material from five behaviours working together, which are refraction that bends the content behind the surface, specular highlights on the edges, a tint that adapts to light and dark content behind it, gel-like morphing when controls change shape, and touch reactions that move the highlight with the finger.

- Apply glass only to the floating navigation and control layer such as tab bars, toolbars, sheets, menus and buttons, and never apply it to content such as lists, cards, cells or media containers, because that separation is Apple's core rule and the source of the hierarchy.

- Let content run edge to edge underneath the floating glass layer, because glass with nothing behind it looks dead and the refraction has nothing to bend.

- Design around the three governing principles, which are hierarchy between content and controls, harmony through concentric corner radii and capsule shapes that echo the device corners, and consistency of the same material across every screen.

- Read the full spec and recipes in [references/liquid-glass-on-android.md](references/liquid-glass-on-android.md) before you write glass code for a new app.

## Choose the variant and the tokens

- Use the regular variant as the default for bars, buttons and floating controls because it adapts its tint for legibility, and reserve the clear variant for controls floating over photos or video where the background is rich and the control carries little text.

- Step corner radii down concentrically so a capsule inside a rounded sheet inside a rounded screen shares one centre, and prefer capsule shapes for floating controls such as the bottom tab bar.

- Inset the floating bottom tab bar from the screen edges by about 16 to 21dp with a bottom margin of 12 to 16dp plus the safe area, and let it shrink or simplify on scroll the way the iOS 26 tab bar minimises.

- Use Inter for text because bundling SF Pro in an Android app is not allowed, with body text at 17sp and large titles at 34sp that collapse to a 17sp Semibold title on scroll.

- Use the iOS semantic accent #007AFF in light mode and #0A84FF in dark mode, with a white background in light mode, a black background in dark mode and cards at #1C1C1E in dark mode.

- Build a frosted glass surface from a background blur of 16 to 30dp, a saturation boost of 1.4 to 1.8, a white tint of 0.65 to 0.75 on bars that carry text, a white hairline border of 0.12 to 0.30 alpha, an inner top highlight and a soft shadow on floating surfaces only.

## Implement it in Jetpack Compose

- Reach for the Backdrop library first because it is the maintained open source engine that reproduces the real material on Android with backdrop capture, vibrancy, blur and lens refraction, published as `io.github.kyant0:backdrop` with `io.github.kyant0:shapes` for capsule shapes under the Apache-2.0 licence.

- Record the content behind the glass into one shared backdrop with `rememberLayerBackdrop` and `Modifier.layerBackdrop` on the source content, then turn each glass surface into a sampler of that backdrop with `Modifier.drawBackdrop`, because the glass component only samples and warps the texture behind it and never draws the effect from its own content.

- Chain the effects in the order vibrancy, then blur, then lens, and draw a scrim in `onDrawSurface` whenever text sits on the glass, because the scrim is what keeps the surface legible over busy content.

- Add the edge highlight, the soft shadow and the inner shadow through the matching drawBackdrop parameters, and use one shared backdrop instance for every glass surface on a screen so they all refract the same content consistently.

- Never use `Modifier.blur` to fake the glass, because it blurs the composable's own content instead of the background behind it, which is the most common failed attempt at this material.

- Fall back to Haze for plain frosted glass on screens that do not need refraction, using `hazeSource` and `hazeBlur` at radius 20dp, and keep the token recipe above for those surfaces.

## Implement it in Views and Flutter

- Build the frosted base in Kotlin Views with BlurView and BlurTarget at radius 20f, and add a static edge highlight and tint drawable on top, because Views has no refraction engine and the honest result is frosted glass rather than liquid glass.

- Build the frosted base in Flutter with ClipRRect and BackdropFilter at blur sigma about 10, and use the liquid_glass_renderer package only when a screen truly needs refraction, because it is a prerelease package and its API can still change.

- Set window background blur to about 80 with `Window.setBackgroundBlurRadius` for dialogs and windows that float over app content, and check `isCrossWindowBlurEnabled` before you rely on it.

## Make the glass react like liquid

- Animate every interruptible motion with springs instead of fixed durations, with damping 0.8 and response 0.3s for sheets and damping 1.0 with response 0.4s for transitions, and squash a pressed glass control to about 0.97 scale while its highlight follows the touch point, because static glass that ignores the finger breaks the illusion faster than a missing effect.

- Morph connected controls into each other where the platform allows it, such as a button expanding into a menu or a tab bar shrinking on scroll, and keep each frame inside the 8.3ms budget at 120Hz without forcing 120Hz on all the time.

- React to device tilt with a subtle highlight shift only on hero surfaces such as a floating player bar, and skip it on ordinary controls where the cost outweighs the effect.

## Ship the fallback and verify

- Gate the effects by platform level, because backdrop blur needs API 31 and lens refraction needs API 33 in the Backdrop library, and serve an opaque surface at 0.92 to 1.0 alpha with the same border and highlight whenever blur is off, the GPU is weak, battery saver is on or the API level is too low.

- Honour reduced transparency and reduced motion system settings by swapping the glass for the opaque surface and the springs for simple fades.

- Test text contrast at 4.5 to 1 in the worst scroll position over the busiest background the screen can show, and test on a low end device because stacked backdrop captures are the first thing to jank on weak GPUs.

- Compare the finished screens against a real iOS 26 reference before you report the work done, and fix any surface that reads as flat tinted plastic instead of glass.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Apple Liquid Glass documentation](https://developer.apple.com/documentation/technologyoverviews/liquid-glass) for the official material definition and adoption guidance straight from Apple.

- [Kyant0 AndroidLiquidGlass on GitHub](https://github.com/Kyant0/AndroidLiquidGlass) for the Backdrop library README and catalog, which are the ground truth for the Compose API, the effect parameters and the per API level limits.

## Alternatives for better results

- Strengthen a flat result with the lens effect, a moving highlight and a press squash before you raise the blur radius, because refraction and reaction sell the material more than extra frost.

- Drop to plain frosted glass on content heavy screens with many stacked surfaces, because one true liquid surface per screen beats five janky ones.
