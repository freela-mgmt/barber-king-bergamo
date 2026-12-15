# Motion review

Reference-authoritative review using emil-design-eng, ask-emil routing, animate, find-animation-opportunities, animation-performance and review-animations standards. Actual browser checks, not an automated test suite. Source native mechanisms preserved; keyboard and reduced-motion corrections documented.

| Before | After | Why |
| --- | --- | --- |
| Compact mobile dropdown did not reproduce measured source menu | Native right-side dialog, widthcalc(100%-40px)/max440,460ms panel,380ms opacity/520ms28px link entry,140ms+45ms stagger | Preserve measured source navigation mechanism. Keyboard opening/Escape/link action is immediate and runs zero animations. |
| Overlapping walkthrough caption fades | Separate caption envelope while photo layers crossfade | Keep reading legible during interpolation; source110ms smoothing retained. |
| TV projection extended beyond visible viewport | Calibrated independent-image homography and fit | New media coordinates require explicit independent calibration; original scene still never reused. |
| Paused/reduced elements retained mutated opacity/inert | Reset all scene captions/images and flat-gallery inert | Every factual scene and gallery action remains usable when motion is cancelled. |
| Inactive picker text inherited60%opacity and failed4.5:1 contrast | Keep full-opacity labels while retaining active/side scale hierarchy | Published Lighthouse identified contrast3.1; semantic palette unchanged. |
| Unqualified hover and smooth keyboard rail changes | Fine-pointer hover only, immediate keyboard rail changes | Avoid sticky touch hover and keyboard delay. |
| TV automatic movement without pointer inertia |30px/s opposing rows, hover/focus deceleration3.2, pointer drag and exponential3.2 fling decay, release cleanup | Preserve source discovery behavior; no React render per frame. |
| Hero plan included unused bundled slider | Active source HeroVideo600ms readiness/8000mszoom implemented; no invented image slideshow | DOM/active component evidence outranks incidental unused CSS. |

Manual pause and OS reduced motion yield zero running animations; hero remains paused, three scenes return to natural flow, gallery stays operable. Dialog close restores focus, real native media played in both viewports, mobile menu keyboard opens immediately. Reading content remains static. No spring/3D SDK needed for planar TV media. Only transform/opacity and justified source clip-path animate. Device-specific GPU performance is not claimed; Lighthouse is a laboratory measurement.
