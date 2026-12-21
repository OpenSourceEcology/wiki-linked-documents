# Documents linked from the Open Source Ecology wiki

Open Source Ecology keeps much of its design work outside the wiki. Parts lists are Google Sheets, build
instructions are Google Slides, and a lot of recent design reasoning is in shared ChatGPT conversations.
A wiki page links to them, but the content lives on someone else's server and is missing from any offline
copy of the wiki.

This repository is a text copy of those documents, taken in December 2026, so they can be searched,
read offline and kept alongside the wiki.

## What is here

| Folder | Contents |
|---|---|
| `google-documents/` | The text of 3,304 Google Docs, Sheets, Slides and Drive folder listings, one file each, grouped by type |
| `ai-chats/` | 810 shared ChatGPT conversations as Markdown, one file each |

Each folder has an `index.tsv` that lists every file with its title, its original address and the wiki
pages that link to it. Each file starts with the same three lines: title, source and the wiki pages.

To find the documents for a machine, search `index.tsv` for the wiki page name, or search the text:

```
grep -ril "power cube" google-documents/ | head
```

## What is not here

- Documents that need a Google sign-in to open.
- Pictures, drawings and spreadsheet formulas. A text copy keeps the words and numbers only. For build work,
  open the original through the `Source` line at the top of each file.

## Using the AI chats

The chats record how a design question was reasoned through. They are working notes, and the answers in
them were not checked against a build. Use them to understand a decision, and take dimensions and
ratings from the build documents.

## Licence

The Open Source Ecology wiki is published under CC BY-SA 4.0, and these are Open Source Ecology's working
documents linked from it.
