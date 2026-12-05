# 4 December 2026 in One Frame III: 54 Stories, 14 Regions

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/sahin99chy/news-image-dec4/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/sahin99chy/news-image-dec4/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

An entry for the [make.fun bounty "Sum up 4 December's world news in one image"](https://make.fun/bounty/news-image-20261204).

One 1024x1024 editorial front page that sums up Friday 4 December 2026:
the Hormuz blockade standoff as the lead, Kyiv's mall strike and damaged
National Opera House, Maria Ressa leaving the ICC witness stand, the
strongest El Niño on record, Harry's denied police protection, India's
quota bills passing 177-65, and Nvidia's Huang grilled in the Senate —
plus a day timeline and 47 short briefs, 54 stories across 14 regions in
all. Every fact is as reported on 4 December 2026 (Reuters, Associated
Press, AFP, Al Jazeera, The Japan Times, The Hindu, WMO). v3 against v2:
same 54 verified stories, same 14 regions — the change is visual
hierarchy, not density. The 47 per-brief ink glyphs are gone, the lead
headline is larger with a bigger scene, the six medium cells are taller
with larger headlines and bigger scenes, and the briefs read cleaner
without the glyph column. Two copy trims only: the lead paragraph ends
at the Friday Brent ease to $92, and the Rajya Sabha headline is
shortened to one line. No facts added, removed or changed.

The image is built as a hand-drawn HTML/CSS layout and rendered to PNG,
so every headline stays crisp and legible — no AI-generated text. `main.ts`
(Node 22, standard library only) copies the image to `/output/entry.png`
deterministically: no network, no clock, no randomness, two runs write
byte-identical output.
