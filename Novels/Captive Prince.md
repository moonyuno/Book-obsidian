---
title: "Captive Prince"
author: "C. S. Pacat"
original_title: "Captive Prince"
status: Unread
rating: ""
volumes_read: 0
volumes_total: 3
genre:
  - Fantasy
  - M/M Romance
  - Political Intrigue
  - Dark Romance
  - Drama
  - War
  - LGBTQ+
mood: []
started: ""
finished: ""
statuspub: complete
en_published: 3
pairing: "Damen x Laurent"
cover: "https://books.google.com/books/content?id=L5SNEAAAQBAJ&printsec=frontcover&img=1&zoom=1&source=gbs_api"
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
>     templateFile: "Templates/Increment Volume.md"
> ```
> ```meta-bind-button
> id: vol-minus
> style: default
> label: "- Vol"
> actions:
>   - type: runTemplaterFile
>     templateFile: "Templates/Decrement Volume.md"
> ```
> ```meta-bind-button
> id: btn-start
> style: default
> label: "Start"
> actions:
>   - type: runTemplaterFile
>     templateFile: "Templates/Set Started Date.md"
> ```
> ```meta-bind-button
> id: btn-finish
> style: default
> label: "Finished"
> actions:
>   - type: runTemplaterFile
>     templateFile: "Templates/Set Finished Date.md"
> ```

> [!synopsis] Synopsis
> Damen is the rightful heir to the throne of Akielos, a celebrated warrior prince whose life is shattered when his half-brother seizes power. Betrayed, stripped of his identity and sent across the border as a slave, Damen finds himself in the court of Vere—the kingdom he has spent his life regarding as an enemy.
>
> His new master is Prince Laurent.
>
> Laurent is beautiful, cold, calculating and dangerous, with a talent for turning every conversation into a weapon and every courtly gesture into a trap. Damen quickly discovers that survival in Vere has less to do with physical strength than with understanding the political game unfolding around him.
>
> There is one fact Damen cannot allow Laurent to learn: who he really is.
>
> Because Laurent has more reason than almost anyone alive to hate Damianos of Akielos.
>
> As rival factions manoeuvre for control of Vere, Damen becomes entangled in Laurent's struggle against the Regent who currently holds power. Their relationship begins with hostility, humiliation and deep mistrust, but circumstances repeatedly force them to rely on one another.
>
> What follows is a slow, tense shift from enemies to reluctant allies, and eventually to something far more dangerous. Beneath the political strategy, military campaigns and battles for succession lies a relationship shaped by grief, revenge, hidden identity and the question of whether trust can survive once the truth is finally revealed.
>
> Across the trilogy, Damen and Laurent are drawn deeper into a conflict that threatens both of their kingdoms, while the secrets between them become increasingly impossible to contain.

## My Notes

## Characters

### Damen

### Laurent

## Quotes
