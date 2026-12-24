# First Advent Prophecies

A Christmas Bible study with a Gospel reading plan grouped by event and a searchable study of Old and New Testament connections. [Open the published study](https://timunrau.github.io/first-advent-prophecies/).

## Christmas reading plan

**The Christmas story** opens with John 1:1–18 on the Word becoming flesh, followed by Luke’s Gospel preface (Luke 1:1–4) and both genealogies (Matthew 1:1–17 and Luke 3:23–38) as background readings. Luke records his genealogy later in his Gospel. The plan covers every verse of Matthew 1–2 and Luke 1–2, bringing related passages together from the announcements through Jesus’ visit to the temple at age twelve. The timing of some scenes across the accounts is uncertain.

## Prophecy and foreshadowing

The study pairs an Old Testament source with a New Testament fulfillment or connection for each of the 109 supplied entries. Ten sections follow Jesus’ life from ancestry and birth through ascension and exaltation and include a section on prophetic types and foreshadowings. **Key passages** gives 15 Old Testament readings with a short explanation of each.

Bible references in both parts of the site open in the Berean Standard Bible (BSB) on [Instant Bible](https://timunrau.github.io/instant-bible/). Use the contents to jump to a section, or use the search and section filter to find a claim, passage, or topic.

## Preview locally

Open `index.html` in a browser. To serve it over HTTP, run the following command and visit <http://localhost:8000/>.

```sh
python3 -m http.server 8000
```

The readings, complete study, and links work with JavaScript disabled. Search and filtering use JavaScript.

## Contribute

Suggest corrections or additions by opening a pull request. Please cite the relevant Old Testament (OT) and New Testament (NT) references. [GitHub repository](https://github.com/timunrau/first-advent-prophecies)

Maintain the study rows and key passages together in `content.tsv` and `index.html`. Separate fields with pipes and multiple references in one field with semicolons. Check that each displayed reference matches its link. See the [Scripture audit](SCRIPTURE-AUDIT.md) for the review of the supplied entries in their original order.

## Deploy to GitHub Pages

In **Settings → Pages → Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and save. GitHub Pages publishes the site on pushes to `main`. The root `.nojekyll` file tells Pages to serve the files directly.
