---
title: "Forced to Wed the Jinxed General"
aliases:
  - "After Being Forced to Marry the Evil Star General"
  - "Evil Star General"
author: "Gu San Yue"
original_title: "被迫嫁给煞星将军后"
pairing: "Yan Mingting × Zhao Yelan"

status: Unread
rating: ""

volumes_read: 0
volumes_total:

genre: [Danmei, Historical, Political, Romance]
cover: "https://sevenseasentertainment.com/wp-content/uploads/2026/12/pressrelease_siteimage_ForcedToWed.jpg"
mood: [funny, lighthearted, sweet]
started:
finished:
statuspub: upcoming
en_published: 0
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
> Zhao Yelan spent years helping a prince win the throne. Now the emperor has ordered him to marry Yan Mingting, a general rumored to bring misfortune to everyone close to him. Zhao Yelan expects their wedding night to be a confrontation. Instead, the general takes one look at him and decides his new husband could use a morning exercise routine. Court intrigue meets an unexpectedly affectionate marriage.

**English edition:** Volume 1 is scheduled for March 2028 in print and ebook. The total English volume count has not been announced. The card uses the publisher’s announcement artwork for now.

[Seven Seas license announcement](https://sevenseasentertainment.com/2026/12/15/seven-seas-licenses-forced-to-wed-the-jinxed-general-bei-po-jia-gei-sha-xing-jiang-jun-hou-danmei-novel-series/) · [Original novel on JJWXC](https://www.jjwxc.net/onebook.php?novelid=4269671)

## My Notes

## Characters

## Quotes
