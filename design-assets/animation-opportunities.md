# First-layout opportunity review

Question: which missing transitions belong to this reference? Actual page, source CSS and rendered composition inspected.

| Candidate | Frequency/purpose | Decision and exact behavior |
| --- | --- | --- |
| Native media readiness | First visit; preventing jarring change | Accept active HeroVideo source600ms opacity and8000ms1.08→1 zoom. Unused HeroSlider1200ms component exists in bundle but is not active in homepage DOM; no invented image slideshow. |
| TV pointer inertia | Occasional discovery/spatial consistency | Preserve source30px/s rows, pointer offset and exponential3.2 decay. No drag on mobile flat gallery; visible controls keep access. |
| Press feedback | Occasional feedback | Accept160ms strong ease-out .97 press in shared design system; reduced motion off. |
| FAQ/menu/keyboard selectors | Frequent information access | Keep immediate, no entrance stagger or delayed keyboard actions. |
| Hours/app prices/address | Functional information | Reject motion of factual reading content; source card organization remains static. |
| Additional parallax/springs/3D | No source gap requiring them | Reject; planar image homography already supplies TV scene without a new rendering SDK. |

Reference timings override generic taste limits. Existing motion is not treated as an opportunity to redesign it. No source code was changed during this read-only opportunity assessment; subsequent implementation follows the accepted rows.
