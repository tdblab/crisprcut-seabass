# Deploying CrispCut with GitHub Desktop

Five repositories under `tdblab`: one hub and four species. Each species is
separate because one genome runs to hundreds of megabytes, and GitHub
recommends a repository stay under about 1 GB.

Your GitHub Pages is served on your own domain, so everything appears under
`https://tirthadasbanerjee.com/`, not `tdblab.github.io`. That domain is set on
your `tdblab.github.io` repository, not on any of these, so nothing below
touches it.

| Repository | What it holds | Address | Unpacked |
| --- | --- | --- | --- |
| `CrispCut` | the hub, no gene data | /CrispCut/ | 116 KB |
| `crispcut-bicyclus` | *Bicyclus anynana* | /crispcut-bicyclus/ | 268 MB |
| `crispcut-zebrafish` | *Danio rerio* | /crispcut-zebrafish/ | 607 MB |
| `crispcut-killifish` | *Nothobranchius furzeri* | /crispcut-killifish/ | 527 MB |
| `crispcut-seabass` | *Lates calcarifer* | /crispcut-seabass/ | 535 MB |

The hub keeps the `CrispCut` name your live site already uses, so every link
you have shared keeps working and now opens the page that lists all four
species. Bicyclus moves to its own repository.

The four species names must match exactly, because the hub's `species.js`
points at those addresses.

## Step 1: turn the existing CrispCut repo into the hub

Your local folder `CrispCut` is a clone of the live Bicyclus site. You are
replacing its contents with the hub, keeping the same repository and address.

1. Unzip `crispcut-hub.zip`. It gives a folder called `crispcut`. Keep it aside
   for a moment; you only need what is inside it.
2. Open the `CrispCut` folder on your machine. Delete everything in it **except
   the hidden `.git` folder**. If you cannot see `.git`, turn on hidden items in
   File Explorer's View menu, so you can be sure you are leaving it alone. That
   folder is what connects this copy to GitHub; deleting it would make Desktop
   forget the repository.
3. Copy everything from inside the unzipped `crispcut` folder into the now-empty
   `CrispCut` folder. You want `index.html`, `species.js`, `assets`, `pipeline`,
   `README.md`, `DEPLOY.md` and the hidden `.nojekyll` sitting directly in
   `CrispCut`, not a `crispcut` folder inside it.
4. In GitHub Desktop, select the `CrispCut` repository. It will list a long set
   of deleted files and a few added ones. That is right: the old Bicyclus data
   is going, the hub is arriving.
5. Type a summary such as `Replace with CrispCut hub` and click
   **Commit to main**.
6. Click **Push origin**.
7. Wait a minute or two, then open `https://tirthadasbanerjee.com/CrispCut/`.
   You should see the four species cards. The search will say it cannot reach
   them yet, which is expected until step 2.

Pages is already switched on for this repository, so there is nothing to
configure.

## Step 2: the four species, same recipe each time

Do these one at a time. Bicyclus first, so the hub has something to find.

1. Unzip the species zip. Each one unpacks to a working folder name of mine, so
   **rename that folder** to the repository name:

   | Zip | Unzips to | Rename the folder to |
   | --- | --- | --- |
   | `crispcut-bicyclus.zip` | `site` | `crispcut-bicyclus` |
   | `crispcut-zebrafish.zip` | `site-zf` | `crispcut-zebrafish` |
   | `crispcut-killifish.zip` | `site-kf` | `crispcut-killifish` |
   | `crispcut-seabass.zip` | `site-sb` | `crispcut-seabass` |

   Put it next to your other repositories, in the same folder `CrispCut` sits in.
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
   `https://tirthadasbanerjee.com/crispcut-bicyclus/`.

Repeat for zebrafish, killifish and sea bass.

Zebrafish will warn that `data/guides_top.tsv` is 55.7 MB. Git warns above
50 MiB and the push still goes through; the hard limit is 100 MiB.

## Step 3: check the whole thing

1. Open `https://tirthadasbanerjee.com/CrispCut/` and search `sox2`. Hits should
   come back from all four species at once.
2. Click one. It should open that species site at that gene, showing guides.
3. On a species page, the dropdown in the header should list the other three and
   "All species".

If the dropdown is missing, the hub has not finished building or its address has
changed. If the hub says "Could not reach" a species, that species' Pages build
has not finished yet.

## Step 4: link it from your site

Add a link to `https://tirthadasbanerjee.com/CrispCut/` under the tools section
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
* **The old Bicyclus pages still show at /CrispCut/**: your browser cached them.
  Press Ctrl+F5 once.
