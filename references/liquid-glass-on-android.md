# Liquid Glass spec and Android implementation reference

Researched 2026-12-04 from Apple-facing documentation summaries, the Wikipedia entry, HIG analyses and the Kyant0 Backdrop library docs. Library versions and API limits were current at research time, so recheck the Backdrop README before a build that depends on exact numbers.

## What Liquid Glass is

- Apple announced Liquid Glass on June 9, 2025 at WWDC25 as one design language across iOS 26, iPadOS 26, macOS Tahoe 26, tvOS 26, visionOS 26 and watchOS 26.

- It replaces the flat design that Jony Ive introduced with iOS 7 in 2013 and moves back toward expressive, physical materials.

- Apple describes the material as the optical properties of glass combined with a sense of fluidity. It is rendered in real time and it is not a static blur.

- The material refracts and slightly bends the content beneath it, reflects the colour and light of surrounding content, carries specular highlights that respond to movement, adapts between a lighter and a darker appearance so text on it stays legible, morphs when controls change shape, and reacts to touch and to device motion like a drop of liquid.

- Two variants exist. The regular variant is the adaptive default for toolbars, tab bars, buttons and floating controls. The clear variant is highly translucent and belongs only over visually rich backgrounds such as photos and video. A glass identity option turns the effect off conditionally and is a switch, not a third style.

- Three principles govern adoption. Hierarchy means controls float on a distinct functional layer above content and shrink, hide or simplify on scroll so content stays primary. Harmony means software geometry aligns with hardware through concentric corner radii and capsule shapes. Consistency means the same material and conventions adapt across window sizes and devices instead of being redesigned per breakpoint.

- The single most repeated rule in Apple's guidance is that Liquid Glass belongs exclusively to the navigation and control layer. Never put it on content such as lists, cards, table cells or media containers.

## iOS 26 component behaviour to mirror

- Tab bar floats above content as an inset glass capsule, inset about 21pt from the left, right and bottom edges, and it can minimise while scrolling. Search often splits into its own trailing capsule.

- Navigation bar turns transparent, its buttons sit on glass shapes, and content scrolls underneath it.

- Toolbar items group onto shared glass backgrounds instead of sitting on one solid bar.

- Sheets float with inset rounded glass edges at partial height and become more opaque as they expand.

- A scroll edge effect fades and blurs content as it passes under floating controls, replacing the old solid bar background and hairline divider, which now fight the system look.

- App icons use a layered glass system with a shimmer that reacts to device movement, and icons can adopt a fully clear appearance.

- Type quick specs are a large page title at 34pt, a compact title at 17pt Semibold and body text at 17pt in SF Pro. On Android, substitute Inter at the same sizes.

- Standard UIKit and SwiftUI components adopt the material automatically when rebuilt with the iOS 26 SDK. Android has no equivalent switch, so every behaviour above is manual work on Android.

## The mental model for Android

- Liquid glass is a real time geometric refraction of the already rendered image behind the surface. This one fact decides the whole architecture.

- A glass component does not draw the effect from its own content. It samples an offscreen texture of what sits behind it and then warps, blurs and tints that texture.

- This is why Modifier.blur can never produce the effect in Compose, because it blurs the composable's own content and not the background.

## Jetpack Compose with the Backdrop library

- The maintained engine is Kyant0's AndroidLiquidGlass, published as io.github.kyant0:backdrop version 2.0.0 with io.github.kyant0:shapes version 1.2.0 for capsule and continuous shapes. It is Apache-2.0 and ships example components for bottom tabs, buttons, toggles and sliders.

- Requirements at research time are minSdk 26 for the library, API 31 for backdrop blur and API 33 for lens refraction, with graceful degradation below those levels.

- Setup in the app module:

```kotlin
dependencies {
    implementation("io.github.kyant0:backdrop:2.0.0")
    implementation("io.github.kyant0:shapes:1.2.0")
}
```

- Core recipe, where one backdrop is recorded once and every glass surface samples it:

```kotlin
Box(Modifier.fillMaxSize()) {
    val backdrop = rememberLayerBackdrop {
        drawRect(Color.White)
        drawContent()
    }
    MainContent(Modifier.layerBackdrop(backdrop))
    Box(
        Modifier
            .drawBackdrop(
                backdrop = backdrop,
                shape = { CircleShape },
                effects = {
                    vibrancy()
                    blur(4f.dp.toPx())
                    lens(16f.dp.toPx(), 32f.dp.toPx())
                },
                onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
            )
            .clickable { }
            .size(48.dp),
        contentAlignment = Alignment.Center
    ) { Icon(...) }
}
```

- The effects chain reads in order. Vibrancy boosts the saturation of the sampled backdrop, blur softens it, and lens applies the refraction that bends content at the edges of the shape.

- The onDrawSurface scrim is a plain translucent fill drawn over the warped backdrop and under the content. Raise its alpha over busy or bright backgrounds until text passes contrast, because legibility failures are the top complaint about glass UIs.

- Highlight, shadow and inner shadow are separate drawBackdrop parameters. The highlight is the bright edge line that sells the curved glass surface, the shadow lifts floating surfaces off the content, and the inner shadow gives the rim its thickness.

- Interactive behaviour comes from the layerBlock and touch handling. Scale the layer slightly on press for the squash, move the highlight with the drag position, and let a spring settle the release, mirroring the damped toggles and sliders in the library catalog.

- Nested glass on glass needs the exportedBackdrop parameter, which re-shares a finished glass surface as the backdrop for the next one and avoids an infinite sampling loop.

- Use one backdrop instance per screen region. Every extra backdrop capture is a full offscreen render of the content behind it, so stacked captures over a scrolling list are the main performance risk on weak GPUs.

## Frosted routes when refraction is not needed

- Haze by Chris Banes is the solid choice for plain frosted glass in Compose. Mark the content with hazeSource, blur the surface with hazeBlur at radius 20dp, and apply a tint, a hairline border and an inner highlight from your design tokens.

- Kotlin Views uses BlurView with a BlurTarget at radius 20f plus a drawable tint and a one pixel light border drawn on top, because there is no refraction path in the Views toolkit.

- Flutter uses ClipRRect followed by BackdropFilter with ImageFilter.blur at sigma about 10 for frosted glass. The liquid_glass_renderer package adds real refraction and is still prerelease, so pin its version and expect API changes.

- Dialogs and floating windows can blur what is behind the window with Window.setBackgroundBlurRadius at about 80 after checking WindowManager.isCrossWindowBlurEnabled, and they need the same opaque fallback when it returns false.

## Fallback matrix

- API 33 and above gets the full material with vibrancy, blur and lens refraction.

- API 31 and 32 gets vibrancy and backdrop blur without the lens, which still reads as quality frosted glass once the highlight and scrim are in place.

- Below API 31, or whenever cross window blur is disabled by battery saver or an OEM skin, serve an opaque surface at 0.92 to 1.0 alpha with the same shape, border and highlight and no blur at all.

- Reduced transparency in system accessibility settings forces the opaque surface. Reduced motion replaces springs and morphs with simple fades.

- Transsion XOS and other aggressive OEM skins can kill background blur at runtime, so detect the disabled state on the device instead of assuming the API level guarantees the effect.

## Verification checklist

- Scroll the busiest screen and confirm the glass refracts the moving content instead of showing a frozen texture.

- Check text contrast at 4.5 to 1 over the brightest and the busiest background the screen can produce.

- Press and drag every glass control and confirm the squash, the moving highlight and the spring release all fire without dropping frames.

- Turn on battery saver and confirm the opaque fallback appears with identical layout.

- Run the screen on a low end device and confirm scrolling stays smooth with the backdrop captures in place.

- Compare against a real iOS 26 screenshot and fix any surface that reads as flat tinted plastic.

## Sources

- Wikipedia, Liquid Glass, at https://en.wikipedia.org/wiki/Liquid_Glass for the announcement date, the platform list and the design principles.

- Apple developer documentation, Liquid Glass technology overview, at https://developer.apple.com/documentation/technologyoverviews/liquid-glass for the official material definition.

- Saglitz, Apple HIG and Liquid Glass iOS 26, at https://saglitz.com/design/apple-hig-liquid-glass for the three principles, the two variants and the type specs.

- Floow, Liquid Glass Design, at https://www.floow.design/blog/ios-26-liquid-glass-design for the per component behaviour changes and the adoption audit.

- Kyant0, AndroidLiquidGlass on GitHub, at https://github.com/Kyant0/AndroidLiquidGlass for the Backdrop library, its API and its version requirements.

- UIGlass, Liquid Glass in Flutter and Jetpack Compose, at https://uiglass.com/liquid-glass-flutter-android/ for the cross framework package comparison and the Modifier.blur warning.
