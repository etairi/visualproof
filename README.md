# VisualProof boards

The site behind <https://visualproof.erkantairi.com>: one board per Lean 4 formalization, drawn
with [VisualProof](https://github.com/LucianoXu/VisualProof). A board is the project's
declaration graph; selecting a theorem shows what its statement rests on (its trusted base) and
the axioms it uses.

## How the site updates

A build host runs one VisualProof server per project. Each server follows a branch of the project
and builds every new commit in a clone of its own. Every 10 minutes a systemd timer there runs
`publish.py`, which:

1. exports the board of each project whose clone holds a new, fully built commit
   (`visualproof export`, a self-contained HTML file; a commit whose build failed or is still
   running is skipped, so the previous board stays up). Fully built means that what the board
   reads is built: the project's `roots`, or else every default target. A board is also exported
   again when its `roots` or the installed VisualProof change;
   - it also draws two previews of the board with `visualproof artwork`: the light board style,
     and the dark "stars" style for visitors in dark mode;
   - each preview lights what the first of the project's `highlight` theorems that the build has
     rests on;
   - the board opens lit the same way. An exported board opens on the plain graph unless its
     address names a place (`#…`), so `publish.py` adds one script to the page, ahead of
     VisualProof's code, that gives an address naming none the selection `tcb(decl(<theorem>))`:
     the whole board, with what the theorem rests on lit. A link to a place still opens there;
2. writes the landing page from `projects.json`, typesetting the math in it with KaTeX
   (`npm install --prefix ~/vp/katex katex` on the build host): the page carries the typeset HTML
   and MathML, and serves KaTeX's stylesheet and fonts itself, with no script;
3. force-pushes the whole site as a single commit to `gh-pages`, which GitHub Pages serves.

`gh-pages` therefore always holds one commit, and the repository does not grow with every board.
GitHub still records a deployment and a "pages build and deployment" run for every push;
`.github/workflows/prune-deployments.yml` deletes the superseded ones after each Pages build, daily
and by hand, so the repository lists only the live deployment. The boards are frozen exports: the graph, each theorem's trusted base and the sources, without the
live review that a VisualProof server offers.

## Adding a project

1. On the build host, start a VisualProof server that follows the project's branch
   (`visualproof serve <git URL> --branch <branch>`). For a private repository, give it a
   read-only deploy key.
2. Add the project to `projects.json`:
   - `slug`: its path on the site;
   - `title` and `description`: what the landing page shows. In the description (and the note),
     TeX between `$` signs is math, as in `$2^{O(n)}\\operatorname{poly}(b)$` (a JSON string
     doubles the backslash); `\\$` is a dollar sign;
   - `repo`, `public`, `branch`;
   - `highlight`: full names of theorems, in order of preference, whose trusted base the preview
     lights, and the board when it opens;
   - `deploy`: the repository's name. The server's clone is found under
     `~/vp/cache/visualproof/deploy/<deploy>-*/`;
   - `roots` (optional): the libraries or modules the board reads, the same as the server's
     `--root` options; without it, the default targets;
   - `note` (optional): a sentence shown on the card.
3. Push to `main`. The next run publishes the project.

## Domain

GitHub Pages serves `gh-pages` under the custom domain in its `CNAME` file. This needs the DNS record
`visualproof CNAME etairi.github.io`.

## Building on GitHub's runners (test)

The build host is temporary, so `.github/workflows/boards-test.yml` tests building and exporting
the boards on GitHub's runners. Start it by hand (Actions → Boards (test) → Run workflow). It
publishes nothing: each board is uploaded as an artifact, with build and export logs that record time
and peak memory.

- Private projects are checked out with a read-only deploy key, stored as the secret
  `DEPLOY_KEY_<SLUG>` (for example `DEPLOY_KEY_SUPERLATTICE_SVP`).
- Each project's `.lake/build` is kept in the Actions cache. Mathlib comes from `lake exe cache get`.
- The vendored `SpherePacking` and `MetricCodes` (about 14 GB of memory to build `MetricCodes`) are
  unpacked from the `vendored-oleans` release.
  - Each asset is `vendored-oleans-<key>.tar.zst`, where
    `key = sha256(lean-toolchain ‖ lake-manifest.json ‖ SpherePacking.lean ‖ MetricCodes.lean)[:16]`.
  - When a key changes, build those modules on a machine with enough memory, pack the files listed
    in the release notes from `.lake/build`, and upload them under the new key.

## License

The code of this repository is under the MIT license (`LICENSE`). The site it publishes also holds
work under other terms:

- the boards: exports of the projects in `projects.json`, whose sources keep their own licenses,
  each with VisualProof's viewer inside (Apache 2.0);
- KaTeX's stylesheet and fonts (MIT), and the fonts Jost and Source Sans 3 (SIL Open Font License
  1.1), each with its license file under `assets/`.
