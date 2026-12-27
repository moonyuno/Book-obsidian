---
cssclasses:
  - classic-note
title: "Tintenblut"
aliases: ["Inkspell"]
author: "Cornelia Funke"
original_title: "Tintenblut"
original_year: 2005
edition: "Hardcover (ISBN 9783791504674)"
publisher: "Dressler"
language: "German"
series: "Tintenwelt"
series_number: 2
status: Unread
rating: ""
pages_read: 0
pages_total: 732
word_count:
cover: "https://res.cloudinary.com/dqikr8cpb/image/upload/q_70,f_auto,fl_keep_iptc/v1777360938/oetinger/cover/pa_9783791504674_024_HC_XL_3D_sticker.jpg"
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
> The world hidden inside a book proves impossible to forget. Meggie ventures into the Inkworld, where magic, storytellers and strange creatures are as real as the dangers lurking in its forests and castles. Once inside, she discovers that a story can be far harder to control than to read.

Reading order: [[Tintenherz]] → **Tintenblut** → [[Tintentod]] → [[Die Farbe der Rache]]

## My Notes

## Characters

## Quotes

## Edition Notes

- Series: Tintenwelt, book 2
- ISBN: 9783791504674
- Page count refers to the listed reference edition.
- [Book source](https://www.oetinger.de/buch/tintenwelt-2-tintenblut/9783791504674)
