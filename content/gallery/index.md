+++
title = "Gallery"
draft = false

# ---------------------------------------------------------------------------
# Gallery Pool Configuration (Generic Multi-Section Partitioning)
# ---------------------------------------------------------------------------
# All images placed in `content/gallery/` form a pool of N pictures.
# Each `[[sections]]` block below draws from the remaining unused pictures:
#   - title:   Section heading displayed above the slideshow
#   - caption: Optional description/subtitle for this section
#   - count:   Number of pictures to take from the remaining pool (m, n, ...).
#              Omit `count` (or set count = -1) to take all remaining pictures.
#   - match:   (Optional) Filename pattern to filter from remaining pool, e.g. "selfie*"
#   - images:  (Optional) Explicit filenames from pool, e.g. ["scene1.jpg", "scene2.jpg"]
#
# To split N pictures into more parts, just add another `[[sections]]` block!
# ---------------------------------------------------------------------------

[[sections]]
title = "IISER-K campus"
caption = "A collection of moments around IISER-K when the sky, lighting, and my mood all happened to cooperate simultaneously."
count = 13

[[sections]]
title = "Campus Pictures — Evenings & Panoramas"
caption = "Quiet corners and wider frames from around the campus."
# count omitted -> takes the remaining (N - 7) pictures automatically

# Example: drop selfies into content/gallery/ and uncomment below:
# [[sections]]
# title = "Random Selfies"
# caption = "Just me being awkward."
# match = "selfie*"
# count = 5
+++

Here are a few moments captured around the IISER-K campus (as I said, I love to wander aimslessly across spacetime).

{{< slideshow >}}

As you can see, the campus looks way more heavenly in these pictures than it actually is! Well, the campus really is beautiful, and all it takes is a few lonely moments to find it.
