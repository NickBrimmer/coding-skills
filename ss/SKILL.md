---
name: ss
description: Read the newest Desktop screenshot, or the newest N with /ss N, where it sits. Use only when the engineer types /ss.
disable-model-invocation: true
---

# Screenshot

1. Find the folder: `defaults read com.apple.screencapture location`; no key → `~/Desktop`.
2. List the newest N (default 1): `ls -t <folder>/Screenshot*.png | head -n N`.
   None found → say so and stop.
3. Read each file at that path. Never move, copy, or rename it.
4. Act on what the images show, in the context of the engineer's request.
5. Last line: ask whether to delete the files read. Delete only on a yes.
