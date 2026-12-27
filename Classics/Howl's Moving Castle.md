---
cssclasses:
  - classic-note
title: "Howl's Moving Castle"
aliases: ["Das wandelnde Schloss"]
author: "Diana Wynne Jones"
original_title: "Howl's Moving Castle"
original_year: 1986
edition: "UK paperback (ISBN 9780007299263)"
publisher: "HarperCollins Children's Books"
language: "English"
series: "World of Howl"
series_number: 1
status: Unread
rating: ""
pages_read: 0
pages_total: 320
word_count:
cover: "https://davidhigham.co.uk/wp-content/uploads/51z5qyQTUNL._SY445_SX342_.jpg"
genre:
  - Fantasy
  - Adventure
  - Romance
  - Fairy Tale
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
> Sophie Hatter, a quiet hatmaker in the magical kingdom of Ingary, is transformed into an elderly woman by the Witch of the Waste. Seeking a way to undo the curse, she enters the wandering castle of the notoriously difficult wizard Howl. An alliance with the fire demon Calcifer draws her into a household of eccentric secrets, tangled spells and unexpected affection.

## My Notes

## Characters

## Quotes

## Edition Notes

- Series: World of Howl, book 1
- ISBN: 9780007299263
- Page count refers to the listed reference edition.
- [Book source](https://davidhigham.co.uk/books-dh/howls-moving-castle/)
