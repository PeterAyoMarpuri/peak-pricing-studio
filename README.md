# Peak Pricing Studio

Hosted copy of the Peak Pricing Studio tool used on saleshunter.io.

- `tool.html`: the tool itself. Claude updates this file; the WordPress page loads it automatically.
- `loader-template.html`: the small snippet pasted once into the WordPress Custom HTML block. `__SRC__` is replaced with this repo's raw file address.

How updates reach the website: the WordPress page runs the loader, the loader downloads the latest `tool.html` from this repository each time the page opens, and the tool appears. No more copying and pasting code into WordPress. Saved proposals, notes and settings stay in the browser on saleshunter.io, so updates never touch them.

If the internet drops, the loader falls back to the last version it loaded successfully.
