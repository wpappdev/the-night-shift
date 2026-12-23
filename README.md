# The Night Shift

A small simulation of an online store at 3am. Orders arrive from three sales channels, pass through webhooks, a queue and a sync worker, and land in the CRM, inventory and fulfillment. Along the way things go wrong (rate limits, timeouts, duplicate webhooks, mismatched SKUs) and the system fixes them without waking anyone.

Live: https://wpappdev.github.io/the-night-shift/

Click any moving order, or any line in the log, to follow it from checkout to packing slip. The night runs from 3:00 to 6:30 am in about three and a half minutes.

One file, no dependencies, no build step: open `index.html`.

A [wpAppDev](https://wpappdev.com) side project, built with Claude.
