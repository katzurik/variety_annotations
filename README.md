# Word check

A small static page for a word-level annotation task. An annotator opens a personal link
(`?pair=<pair>&a=<code>`), sees one highlighted word at a time, and says which of two closely
related language varieties it belongs to.

- `index.html`: the page.
- `config.js`: address of the script that receives the answers. Empty means preview mode.
- `data/<pair>.json`: the items of one pair (sentence and highlighted span).

Sentences come from FLORES+ (CC BY-SA 4.0).
