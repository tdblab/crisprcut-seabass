# Deploying CRISPRCut with GitHub Desktop

Fifteen repositories under `tdblab`: one hub and fourteen species. Each species is
separate because one genome runs to hundreds of megabytes, and GitHub
recommends a repository stay under about 1 GB.

Your GitHub Pages is served on your own domain, so everything appears under
`https://tirthadasbanerjee.com/`, not `tdblab.github.io`. That domain is set on
your `tdblab.github.io` repository, not on any of these, so nothing below
touches it.

| Repository | Species | Unzips to |
| --- | --- | --- |
| `CRISPRCut` | the hub, no gene data | `crisprcut` |
| `crisprcut-bicyclus` | *Bicyclus anynana* | `site` |
| `crisprcut-zebrafish` | *Danio rerio* | `site-zf` |
| `crisprcut-killifish` | *Nothobranchius furzeri* | `site-kf` |
| `crisprcut-seabass` | *Lates calcarifer* | `site-sb` |
| `crisprcut-drosophila` | *Drosophila melanogaster* | `site-dm` |
| `crisprcut-aedes` | *Aedes aegypti* | `site-aa` |
| `crisprcut-anopheles` | *Anopheles gambiae* | `site-ag` |
| `crisprcut-silkmoth` | *Bombyx mori* | `site-bm` |
| `crisprcut-monarch` | *Danaus plexippus* | `site-dp` |
| `crisprcut-heliconius` | *Heliconius melpomene* | `site-hm` |
| `crisprcut-human` | *Homo sapiens* | `site-hs` |
| `crisprcut-mouse` | *Mus musculus* | `site-mm` |
| `crisprcut-papilio-machaon` | *Papilio machaon* | `site-pm` |
| `crisprcut-papilio-xuthus` | *Papilio xuthus* | `site-px` |

Every repository is renamed from the old `CRISPRCut` spelling to `CRISPRCut`,
so the addresses change with it. Rename the repositories on GitHub **before**
pushing these files, or the hub will point at pages that do not exist yet.

Old links stop working once a repository is renamed. GitHub forwards the
repository page itself, but it does not forward GitHub Pages addresses, so
anything already shared that points at `/CRISPRCut/` needs updating.

The species folder names must match exactly, because the hub's `species.js`
points at those addresses.

## Step 1: rename the repositories, then update the hub

Do the renaming first, on GitHub, in a browser. For each repository open it,
go to **Settings**, and change the name at the top:

| Old name | New name |
| --- | --- |
| `CRISPRCut` | `CRISPRCut` |
| `crisprcut-bicyclus` | `crisprcut-bicyclus` |
| `crisprcut-<species>` | `crisprcut-<species>` for all the rest |

GitHub Desktop picks the new name up on its own, though you may need to use
**Repository, Repository settings** if it looks confused. The local folder on
your machine keeps its old name unless you rename it yourself, which is fine
and changes nothing.

With that done, update the hub's contents:

1. Unzip `crisprcut-hub.zip`. It gives a folder called `crisprcut`. Keep it aside
   for a moment; you only need what is inside it.
2. Open the `CRISPRCut` folder on your machine. Delete everything in it **except
   the hidden `.git` folder**. If you cannot see `.git`, turn on hidden items in
   File Explorer's View menu, so you can be sure you are leaving it alone. That
   folder is what connects this copy to GitHub; deleting it would make Desktop
   forget the repository.
3. Copy everything from inside the unzipped `crisprcut` folder into the now-empty
   `CRISPRCut` folder. You want `index.html`, `species.js`, `assets`, `pipeline`,
   `README.md`, `DEPLOY.md` and the hidden `.nojekyll` sitting directly in
   `CRISPRCut`, not a `crisprcut` folder inside it.
4. In GitHub Desktop, select the `CRISPRCut` repository. It will list a long set
   of deleted files and a few added ones. That is right: the old Bicyclus data
   is going, the hub is arriving.
5. Type a summary such as `Replace with CRISPRCut hub` and click
   **Commit to main**.
6. Click **Push origin**.
7. Wait a minute or two, then open `https://tirthadasbanerjee.com/CRISPRCut/`.
   You should see the 14 species cards. The search will say it cannot reach
   them yet, which is expected until step 2.

Pages is already switched on for this repository, so there is nothing to
configure.

## Step 2: the species, same recipe each time

Do these one at a time. Bicyclus first, so the hub has something to find.

1. Unzip the species zip. Each one unpacks to a working folder name of mine, so
   **rename that folder** to the repository name:

   | Zip | Unzips to | Rename the folder to |
   | --- | --- | --- |
   | `crisprcut-bicyclus.zip` | `site` | `crisprcut-bicyclus` |
   | `crisprcut-zebrafish.zip` | `site-zf` | `crisprcut-zebrafish` |
   | `crisprcut-killifish.zip` | `site-kf` | `crisprcut-killifish` |
   | `crisprcut-seabass.zip` | `site-sb` | `crisprcut-seabass` |
   | `crisprcut-drosophila.zip` | `site-dm` | `crisprcut-drosophila` |
   | `crisprcut-aedes.zip` | `site-aa` | `crisprcut-aedes` |
   | `crisprcut-anopheles.zip` | `site-ag` | `crisprcut-anopheles` |
   | `crisprcut-silkmoth.zip` | `site-bm` | `crisprcut-silkmoth` |
   | `crisprcut-monarch.zip` | `site-dp` | `crisprcut-monarch` |
   | `crisprcut-heliconius.zip` | `site-hm` | `crisprcut-heliconius` |
   | `crisprcut-human.zip` | `site-hs` | `crisprcut-human` |
   | `crisprcut-mouse.zip` | `site-mm` | `crisprcut-mouse` |
   | `crisprcut-papilio-machaon.zip` | `site-pm` | `crisprcut-papilio-machaon` |
   | `crisprcut-papilio-xuthus.zip` | `site-px` | `crisprcut-papilio-xuthus` |

   Put it next to your other repositories, in the same folder `CRISPRCut` sits in.
2. In GitHub Desktop: **File → Add local repository**, **Choose...**, pick that
   folder.
3. Desktop will say the directory is not a Git repository and offer a link to
   **create a repository** instead. Click that link.
4. In the dialog: leave **Name** as it is, leave **Git ignore** on **None**, and
   leave **License** on **None**. Git ignore must stay None, or it will quietly
   leave files out. Click **Create repository**.
5. Type a summary such as `Guide atlas: Bicyclus anynana` and click
   **Commit to main**. On the bigger three this takes a few minutes while
   Desktop reads 14,000 to 29,000 files, and it may look frozen. Let it run.
6. Click **Publish repository** at the top. In the dialog, **untick "Keep this
   code private"**, then click **Publish repository**. The upload is a few
   hundred megabytes, so give it time.
7. On github.com, open the new repository, click **Settings**, then **Pages** in
   the left sidebar. Under Build and deployment set Source to **Deploy from a
   branch**, Branch to **main**, folder to **/ (root)**, and click **Save**.
8. Wait a minute or two, then open its address, for example
   `https://tirthadasbanerjee.com/crisprcut-bicyclus/`.

Repeat for each remaining species in the table above. They are independent, so you can stop after a few and carry on another day; the hub shows whichever are up and offers a direct link for the rest.

Zebrafish will warn that `data/guides_top.tsv` is 55.7 MB. Git warns above
50 MiB and the push still goes through; the hard limit is 100 MiB.

## Step 3: check the whole thing

1. Open `https://tirthadasbanerjee.com/CRISPRCut/` and search `sox2`. Hits should
   come back from all 14 species at once.
2. Click one. It should open that species site at that gene, showing guides.
3. On a species page, the dropdown in the header should list the other three and
   "All species".

If the dropdown is missing, the hub has not finished building or its address has
changed. If the hub says "Could not reach" a species, that species' Pages build
has not finished yet.

## Step 4: link it from your site

Add a link to `https://tirthadasbanerjee.com/CRISPRCut/` under the tools section
of your homepage, so the hub is the single entry point rather than any one
species.

## Adding the next species later

`species.js` in this repository is the only list. Add an entry, commit, push,
and both the hub and every species site pick it up. Nothing else changes.

## If something goes wrong

* **Desktop says the repository already exists**: you already added that folder.
  Pick it from the repository list at the top left instead of adding it again.
* **"Keep this code private" was left ticked**: Settings → General → Change
  visibility → make public. Pages will not serve a private repository on a free
  account.
* **Pages shows 404 after a successful push**: the branch or folder in
  Settings → Pages does not match. It should be `main` and `/ (root)`.
* **The page is one huge logo with everything stacked underneath**: you are
  looking at `index.html` on its own, without the `assets` folder beside it.
  Open the page from the unzipped folder, not from a single file you saved out
  of it.
* **The page loads but is blank or unstyled**: the hidden `.nojekyll` file is
  missing from the repository root. It is in every zip. Without it GitHub hides
  folders whose names begin with an underscore.
* **A file is rejected as over 100 MB**: nothing in these builds is that large,
  so check you have not copied a genome FASTA in by accident. The builds contain
  no genome files.
* **The old Bicyclus pages still show at /CRISPRCut/**: your browser cached them.
  Press Ctrl+F5 once.
