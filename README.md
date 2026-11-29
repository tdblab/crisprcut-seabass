<p align="center"><img src="assets/logo.svg" alt="CrispCut" width="360"></p>

# CrispCut

Precomputed, off-target-verified SpCas9 guides for every protein-coding gene of
a genome, each one paired with primers for amplicon sequencing. Built for
non-model organisms, where no such resource exists. CrispCut is the
precomputed companion to [NEO-CRISPR](https://github.com/tdblab/NEO-CRISPR):
that tool designs guides on demand for a genome you supply, this one ships the
answers already computed and checked.

This repository covers *Lates calcarifer*, the Asian sea bass or barramundi
(assembly TLL_Latcal_v3, GCF_001640805.2): 25,237 coding genes, 252,329
guides, every one scanned against the whole 676 Mb genome. 87.2% of genes have
at least one guide with no off-target site anywhere in the genome within two
mismatches.

Adding a species means running the pipeline below over its genome FASTA and
GTF; nothing in the site code is specific to *Bicyclus*. The species name shown
in the header comes from `data/meta.json`.

The site is **entirely static**. There is no server, no database and no API
call. Every page is HTML plus data files loaded from `data/`. It will run from
GitHub Pages, Cloudflare Pages, an S3 bucket, or a USB stick.

## The other species

This is one species of CrispCut. The list of all of them lives in
[`tdblab/CrispCut`](https://github.com/tdblab/CrispCut), and this site reads it
from there to fill the species switcher in its header. If the hub cannot be
reached, the switcher does not appear and everything else works as before.

Hub: **https://tirthadasbanerjee.com/CrispCut/**, which searches every species at
once. Its DEPLOY.md has the steps for putting all of this on GitHub Pages.

## What is in here

```
index.html              app shell
start.bat / start.sh    optional local web server, for development
assets/app.css          styles
assets/app.js           search, gene pages, exon map, export
data/meta.js            build parameters (also as meta.json)
data/search.js          search index over all genes
data/genes/0..255/*.js  one file per gene: CDS, guides, primers
data/seqindex/*.js      sampled k-mer index for sequence search
data/guides_top.tsv     every published guide as one plain table
```

## Using it

Every part of the interface is explained on the **Manual** page inside the site,
in plain language and with no assumed CRISPR background. It sits next to Methods
in the top bar, or open `#/manual` directly. Methods covers how the data was
produced; the Manual covers how to read it.

## Running it locally

**Open `index.html`.** That is all: no server, no Python, no terminal. It
works from a folder, from a USB stick, and with no network at all.

This works because every data file is a classic script rather than JSON fetched
over the network (see *Data format* below). Browsers block `fetch()` over
`file://`, which is what breaks most static data sites when opened from disk;
loading a `<script>` from disk is still allowed, so CrispCut sidesteps it.

If you would rather serve it properly while developing, `start.bat` (Windows)
or `./start.sh` (macOS, Linux) will serve this folder at
<http://localhost:8765>.

## Data format

Each data file calls a single registry function with its payload:

```js
__ng("gene:LOC112044525", { "id": "LOC112044525", "sym": "Optix", ... });
```

The payload is ordinary JSON. To read one in a script, strip the wrapper:

```python
import json
raw = open("data/genes/LOC112/LOC112044525.js").read()
gene = json.loads(raw[raw.index(",") + 1 : raw.rindex(");")])
```

For anything bulk, use **`data/guides_top.tsv`** instead. It holds every published guide
for every gene, with scores, off-target counts and primers, as one plain table.
That is the intended route for reuse and needs no unwrapping.
`data/meta.json` is also kept as plain JSON.

The sequence-search shards hold base64-encoded `Uint32` pairs rather than JSON
numbers, which keeps that index at 20 MB instead of about 30 MB.


- **Coding sequence only.** Guides never cross a splice junction and are never
  placed in UTRs, introns or regulatory regions.
- **Substitutions only.** Insertions and deletions within the protospacer are
  not searched.
