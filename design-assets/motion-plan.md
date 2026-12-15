# Motion plan — Premium Barber Shop reproduction

Emil/ask-emil question: preserve source scroll narrative and opposing TV rails while allowing immediate keyboard access and motion cancellation. Route: animate for native CSS/RAF, animation-performance for direct DOM updates; no extra animation SDK. Native dialog supplies browser focus containment rather than a custom overlay primitive. Source is native React/RAF/CSS; WebGL is unnecessary for a planar TV image.

| Section | Purpose/frequency | Trigger/properties/timing | Mobile/reduced motion |
| --- | --- | --- | --- |
| Hero | First visit media continuity | Independent stock film, active HeroVideo600ms opacity and8000ms1.08→1 zoom; inactive HeroSlider1200ms crossfade is not rendered | Same composition; pause button and reduced motion use static poster |
| Header | Navigation state | 300ms background; avoid animating layout-dependent padding | Immediate keyboard toggle; native menu state |
| Reels | Discovery, occasional | Horizontal scroll snap, 700ms hover zoom; 320ms progress | Touch scroll, arrows; immediate reduced/manual scroll |
| Walkthrough | Marketing explanation | 500vh, sticky viewport, 110ms exponential smoothing; scene crossfade and 6%/5% entry clip28px→0 | Same three scenes; reduced/manual natural-flow cards |
| TV gallery | First visit discovery | 420vh desktop/360vh mobile, independent room zoom→screen→zoomout. Estimated independent-image homography, source native RAF mechanism. Opposing rows30px/s, hover velocity response3.2 and decay3.2. Progress300ms | Flat2×2 content after mobile zoom; keyboard controls and selected-post button. Reduced/manual flat gallery, no long empty track |
| Tabs, FAQ, platform/media dialogs | Information access | Immediate state; keyboard never delayed | Same; native dialog close and Escape |
| Location, app steps, hours, footer | Readable factual content | Static | Same; no speculative decorations |

Original branded preloader film omitted for rights/performance. Measured timings come from source module snippets; homography coordinates and media-specific camera framing are explicit estimates for a new generated room. No source assets published. Layout-height transitions are avoided. Native RAF writes directly to refs without React render per frame, bounded to visible stories. Full control remains when paused/reduced.
