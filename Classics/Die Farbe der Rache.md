---
cssclasses:
  - classic-note
title: "Die Farbe der Rache"
aliases: ["The Colour of Revenge"]
author: "Cornelia Funke"
original_title: "Die Farbe der Rache"
original_year: 2023
edition: "Hardcover (ISBN 9783751300070)"
publisher: "Dressler"
language: "German"
series: "Tintenwelt"
series_number: 4
status: Unread
rating: ""
pages_read: 0
pages_total: 352
word_count:
cover: "https://res.cloudinary.com/dqikr8cpb/image/upload/q_70,f_auto,fl_keep_iptc/v1776561941/oetinger/cover/pa_9783751300070_003_HC_XL_3D_sticker.jpg"
genre:
  - Fantasy
  - Adventure
  - Coming-of-Age
mood: []
started:
finished:
---

```dataviewjs
const p = dv.current();

const h =
    dv.container.createEl(
        "div",
        { cls: "cl-note-header" }
    );

if (p.cover) {
    h.createEl(
        "img",
        {
            cls: "cl-note-cover",
            attr: {
                src: String(p.cover)
            }
        }
    );
}

const m =
    h.createEl("div");

if (p.author) {
    m.createEl(
        "div",
        {
            cls: "cl-note-author",
            text: String(p.author)
        }
    );
}

if (p.original_year) {
    m.createEl(
        "div",
        {
            cls: "cl-note-meta-line",
            text:
                "First published: " +
                p.original_year
        }
    );
}

if (p.edition) {
    m.createEl(
        "div",
        {
            cls: "cl-note-meta-line",
            text:
                "Edition: " +
                p.edition
        }
    );
}

if (p.publisher) {
    m.createEl(
        "div",
        {
            cls: "cl-note-meta-line",
            text:
                "Publisher: " +
                p.publisher
        }
    );
}

if (p.language) {
    m.createEl(
        "div",
        {
            cls: "cl-note-meta-line",
            text:
                "Language: " +
                p.language
        }
    );
}
if (p.genre) {
    const genres = dv.array(p.genre)
        .array()
        .map(g => String(g));

    m.createEl(
        "div",
        {
            cls: "cl-note-meta-line",
            text: "Genre: " + genres.join(" · ")
        }
    );
}

if (p.word_count) {
    m.createEl(
        "div",
        {
            cls: "cl-note-meta-line",
            text:
                Number(
                    p.word_count
                ).toLocaleString() +
                " words"
        }
    );
}
```

`INPUT[inlineSelect(option(Unread), option(Reading), option(On Hold), option(Finished), option(Dropped)):status]`
`INPUT[inlineSelect(option(⭐), option(⭐⭐), option(⭐⭐⭐), option(⭐⭐⭐⭐), option(⭐⭐⭐⭐⭐)):rating]`

Pages:
`INPUT[number:pages_read]`
/
`INPUT[number:pages_total]`

---

> [!synopsis] Synopsis
> The fourth book returns to the Inkworld and explores a new form of magic: the power of images. An old grudge threatens the world of the story once more, raising the question of whether an illustration can be as dangerous as the written word. Read after the original trilogy.

Reading order: [[Tintenherz]] → [[Tintenblut]] → [[Tintentod]] → **Die Farbe der Rache**

## My Notes

## Characters

## Quotes

## Edition Notes

- Series: Tintenwelt, book 4
- ISBN: 9783751300070
- Page count refers to the listed reference edition.
- [Book source](https://www.oetinger.de/buch/tintenwelt-4-die-farbe-der-rache/9783751300070)
