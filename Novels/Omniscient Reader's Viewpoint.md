---
title: "Omniscient Reader's Viewpoint"
aliases:
  - "ORV"
  - "Omniscient Reader"
  - "전지적 독자 시점"
author: "singNsong"
original_title: "전지적 독자 시점"
pairing: ""
status: Unread
rating: ""
volumes_read: 0
volumes_total:
genre:
  - Korean Web Novel
  - Fantasy
  - Action
  - Apocalypse
  - Survival
  - Metafiction
cover: "https://images.yenpress.com/imgs/9798400903526.jpg?h=612&s=9fcb4a1814e1c5681e6fc5a604aca06a&type=books&w=408"
mood: [angsty, dark, suspenseful]
started:
finished:
statuspub: ongoing
en_published: 5
---

```dataviewjs
const p = dv.current();
const h = dv.container.createEl("div", { cls: "nnote-header" });
if (p.cover) h.createEl("img", { attr: { src: String(p.cover) }, cls: "nnote-cover" });
const m = h.createEl("div", { cls: "nnote-meta" });
if (p.author) m.createEl("div", { text: String(p.author), cls: "nnote-author" });
if (p.original_title) m.createEl("div", { text: String(p.original_title), cls: "nnote-orig" });
if (p.pairing) m.createEl("div", { text: String(p.pairing), cls: "nnote-pairing" });
if (p.published) m.createEl("div", { text: "EN release: " + String(p.published), cls: "nnote-pub" });
if (p.en_published > 0) {
  const enNum = Number(p.en_published);
  const enTotal = p.volumes_total ? Number(p.volumes_total) : 0;
  const isComplete = enTotal > 0 && enNum >= enTotal;
  const enText = "EN: " + enNum + "/" + (enTotal || "?") + (isComplete ? " (complete)" : " vols out");
  m.createEl("div", { text: enText, cls: "nnote-en" });
}
const genres = Array.isArray(p.genre) ? p.genre.join(" · ") : (p.genre || "");
if (genres) m.createEl("div", { text: genres, cls: "nnote-genre" });
```

`INPUT[inlineSelect(option(Unread), option(Reading), option(On Hold), option(Finished), option(Dropped)):status]` `INPUT[inlineSelect(option(⭐), option(⭐⭐), option(⭐⭐⭐), option(⭐⭐⭐⭐), option(⭐⭐⭐⭐⭐)):rating]` `INPUT[number:volumes_read]` / `INPUT[number:volumes_total]` `BUTTON[vol-plus]` `BUTTON[vol-minus]` `BUTTON[btn-start]` `BUTTON[btn-finish]`

> [!mb-defs]-
> ```meta-bind-button
> id: vol-plus
> style: default
> label: "+ Vol"
> actions:
>   - type: runTemplaterFile
>     templateFile: "Programming Stuff/Templates/Increment Volume.md"
> ```
> ```meta-bind-button
> id: vol-minus
> style: default
> label: "- Vol"
> actions:
>   - type: runTemplaterFile
>     templateFile: "Programming Stuff/Templates/Decrement Volume.md"
> ```
> ```meta-bind-button
> id: btn-start
> style: default
> label: "Start"
> actions:
>   - type: runTemplaterFile
>     templateFile: "Programming Stuff/Templates/Set Started Date.md"
> ```
> ```meta-bind-button
> id: btn-finish
> style: default
> label: "Finished"
> actions:
>   - type: runTemplaterFile
>     templateFile: "Programming Stuff/Templates/Set Finished Date.md"
> ```

> [!synopsis] Synopsis
> Kim Dokja has spent years following an obscure web novel that most readers abandoned long ago. When a routine journey home turns into the opening of its apocalyptic survival game, he recognizes the rules before anyone else does. The story's protagonist, Yoo Joonghyuk, is now a real person, and Dokja must decide how to use his knowledge of the future to keep himself and his companions alive.
>
> Knowing the original plot is an extraordinary advantage, but every decision he makes can change the story he once knew.

**English edition:** Ize Press has published five novel volumes as of December 29, 2026. Volume 6 is scheduled for March 30, 2027. The final English volume count is not yet confirmed. This entry tracks the prose novel, not the manhwa. The story is not officially classified as BL.

[Official English novel series](https://yenpress.com/series/omniscient-reader-s-viewpoint-novel) · [Volume 1](https://yenpress.com/titles/9798400903526-omniscient-reader-s-viewpoint-novel-vol-1) · [Volume 5](https://yenpress.com/titles/9798400905520-omniscient-reader-s-viewpoint-novel-vol-5) · [Volume 6](https://yenpress.com/titles/9798400905551-omniscient-reader-s-viewpoint-novel-vol-6)

## My Notes

## Characters

- Kim Dokja
- Yoo Joonghyuk
- Han Sooyoung

## Quotes
