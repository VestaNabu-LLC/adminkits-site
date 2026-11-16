# adminkits.monaidea.com

Monaidea's Admin Kits: workbooks sold from their own pages. Rules for anyone
changing it: `CLAUDE.md`.

A page under `pages/` holds content only. The stamper of the Monaidea brand
(repository `VestaNabu-LLC/monaidea`, folder `brand/`) writes the finished
pages into this repository; they are committed, and GitHub Pages serves `main`
as it is. A check on every push fails when the committed files are not what
the stamper writes.

```sh
git clone --depth 1 https://github.com/VestaNabu-LLC/monaidea ../monaidea   # once; later: git -C ../monaidea pull
node ../monaidea/brand/stamp.mjs .            # then commit what it wrote
```
