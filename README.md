# YouTube Age Filter for Tampermonkey

A Tampermonkey userscript that filters YouTube videos by visible upload age and can hide videos YouTube labels as made with AI.

The script is controlled entirely from the Tampermonkey extension menu. There is no floating page menu, because YouTube's current layout and single-page-app behavior can make injected page menus unreliable.

## Features

- Filter YouTube videos by maximum visible age:
  - 1 month
  - 3 months
  - 6 months
  - 1 year
- Enable or disable the filter from the Tampermonkey extension menu.
- Optionally hide videos where YouTube does not expose a visible upload date.
- Optionally hide videos labeled as AI (off by default).
- Supports English and Portuguese YouTube date labels.
- Reapplies automatically as YouTube dynamically loads more videos.
- Works across normal YouTube navigation without needing a full page reload.

## AI filter

Choose **Hide videos labeled as AI** in the Tampermonkey menu to turn it on.

- It hides videos that carry YouTube's own "Made with AI" disclosure, added by the creator or by YouTube. AI videos without that label are not detected.
- YouTube does not show the label on video cards, so the script asks YouTube about each video as it comes near the screen (about 40 KB per video, sent without your cookies). Labeled videos can appear briefly before they are hidden.
- Playlist and mix cards are not checked.

## Supported date labels

The script detects labels such as:

```text
3 days ago
2 weeks ago
5 months ago
1 year ago
Streamed 2 days ago
ha 3 dias
ha 2 semanas
ha 5 meses
ha 1 ano
há 3 dias
há 2 semanas
há 5 meses
há 1 ano
3 dias atrás
há 52 min.
há 23 h
há 2 sem.
```

It also understands YouTube's compact labels:

```text
8h ago
30m ago
3d ago
2w ago
2 wk ago
3mo ago
1y ago
2 yr ago
```

In compact labels, `m` means minutes and `mo` means months.

When the same card shows more than one date-like text, such as a title that says "10 years ago", the script uses the video's upload date rather than the title.
