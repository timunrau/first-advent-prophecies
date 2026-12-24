# First Advent Prophecies

A Christmas Bible study with a chronological Gospel reading plan and a searchable study of Old and New Testament connections. [Open the published study](https://timunrau.github.io/first-advent-prophecies/).

## Christmas reading plan

**The Christmas story, in order** opens with John 1:1–18 as a prologue on the Word becoming flesh. Twelve readings from Matthew and Luke then follow the announcements leading up to Jesus’ birth, his birth in Bethlehem, and his early years. The Gospel accounts overlap, and the exact sequence of some events is uncertain.

## Prophecy and foreshadowing

The study pairs an Old Testament source with a New Testament fulfillment or connection for each of the 109 supplied entries. Ten sections follow Jesus’ life from ancestry and birth through ascension and exaltation and include a section on prophetic types and foreshadowings. **Key passages** gives 15 Old Testament readings with a short explanation of each.

The entries reflect the supplied study connections. Interpretations and counts of messianic prophecies vary, and some Old Testament passages have an immediate historical setting as well as a messianic reading.

Bible references in both parts of the site open on Bible Gateway in the King James Version (KJV). Use the contents to jump to a section, or use the search and section filter to find a claim, passage, or topic.

## Preview locally

Open `index.html` in a browser. To serve it over HTTP, run the following command and visit <http://localhost:8000/>.

```sh
python3 -m http.server 8000
```

The readings, complete study, and links work with JavaScript disabled. Search and filtering use JavaScript.

## Contribute

Suggest corrections or additions by opening a pull request. Please cite the relevant Old Testament (OT) and New Testament (NT) references. [GitHub repository](https://github.com/timunrau/first-advent-prophecies)

The supplied transcription in `content.tsv` records the original wording, references, and order. Its fields are delimited by pipes. The page content is maintained in `index.html`. When editing the page, check the displayed references against the linked passages.

## Deploy to GitHub Pages

In **Settings → Pages → Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and save. GitHub Pages publishes the site on pushes to `main`. The root `.nojekyll` file tells Pages to serve the files directly.
