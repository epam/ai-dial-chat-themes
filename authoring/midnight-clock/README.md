# Midnight Clock

A polar bear borrows the chat's add button for a jammed New Year clock. A raven pecks the ice loose, rides out on the cuckoo perch at midnight, and bows. The bear returns the button before the two leave. The story plays silently.

The desktop and mobile Lottie JSON and the poster SVG in this directory are the maintained artwork. The copies in `new-year-default@1.6.1` are byte-identical with hash-addressed filenames. The compact mobile framing keeps both characters near the top edge of the composer. The poster shows the raven's bow.

The bear uses the original cranberry-scarf vectors from Polar Bears. The raven uses the bill, flight feathers and amber eye from Halloween Ravens. Its flight feathers fold at rest, and the bow hinges above the toes on the perch. The bear takes off and lands in separate poses, braces with fixed footprints and sits back when the handle gives.

## Playback

The scene uses `composer-anchor-v1` and `interaction-button-props-v1`. Its single button track lasts 510 frames at 30 fps. It borrows at frame 96, breaks the ice at 252, reveals midnight at 282 and restores the control at 455. The bear's paw and the handle use matching contact poses during pickup, the shove and the return. When a control fails eligibility or fitting, `bp-drawn:0` supplies the handle. Reduced motion uses a three-second poster.

The budget per variant is one Lottie player, two actors, one copy with at most 40 DOM nodes, 32 Lottie layers, 350 generated SVG elements and 220 KiB of animation data. Validate the catalog with `node scripts/check-celebration-packs.mjs` and its tests with `node --test scripts/check-celebration-packs.test.mjs`. The Chat Storybook story is **New Year → Midnight Clock**.

## Delivery

The standard New Year pack keeps the previous scene inventory and adds `midnight-clock` to the ordinary gift-click pool when admitted by the host. A deployment with a compatible Chat runtime can add `new-year/midnight-clock` to its existing `UI_EVENT_EXTERNAL_SCENES` allowlist or managed `ui.celebrationDelivery.externalScenes`. It uses `UI_EVENT=new-year` and `UI_EVENT_DELIVERY_MODE=prefer-external`. Update `UI_EVENT_DELIVERY_REVISION` when applying the revised policy.

To roll back, remove this scene from the allowlist or select the retained `new-year-default@1.5.1` with a new catalog revision. Playback still uses the host's normal scene selection and seasonal preferences.
