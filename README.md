# C2SM User Landing Page

## Zensical

The site is built with [Zensical](https://zensical.org), the successor of Material for MkDocs.
The configuration lives in `zensical.toml`. For full documentation visit <https://zensical.org/docs/>.

### Quick Start

> [!TIP]
> You can also preview any open pull request at
> [https://c2sm.github.io/pr-preview/pr-&lt;pr-id&gt;/](https://c2sm.github.io/pr-preview/pr-<pr-id>/)
<!-- -->
> [!IMPORTANT]
> To run the serve script, you need to first install [uv](https://docs.astral.sh/uv/getting-started/installation/).

Clone this repository on your PC/laptop, then run `./serve` to preview the documentation in a browser:

```console
git clone git@github.com:C2SM/c2sm.github.io.git
cd c2sm.github.io
./serve
```

The documentation is served at [http://localhost:8000/](http://localhost:8000/) and is rebuilt and reloaded
when changed files are saved.

To build the docs in a `site` sub-directory (as done in CI):

```bash
./serve build --strict --clean
```

### Using Zensical Manually

Install the dependencies (Zensical needs Python 3.11 or newer):

```console
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

The following commands are available:

* `zensical serve` - Start the live-reloading docs server.
* `zensical build --strict --clean` - Build the documentation site and abort on warnings.
* `zensical --help` - Print help message and exit.

## Project layout

    zensical.toml # The configuration file.
    overrides/    # Template overrides (Plausible analytics).
    docs/
        index.md  # The documentation homepage.
        SUMMARY.md  # The navigation (literate-nav).
        posts/    # News posts shown on the homepage.
        ...       # Other markdown pages, images and other files.

## Markdown linting

All Markdown files are checked with
[markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) on every push and pull request.
The rules are configured in `.markdownlint-cli2.yaml` and adapted to Zensical
(4-space list indentation, admonitions, inline HTML elements, 120-character lines).
The `SUMMARY.md` navigation files are excluded there as well.

External links in `docs/` must carry an icon and open in a new tab. `scripts/format_external_links.py` adds both,
and a GitHub workflow fails if a link is not formatted.

### Setup

Install the [pre-commit](https://pre-commit.com) hooks once after cloning. Node.js is not required, since pre-commit
installs it automatically on the first run:

```console
pip install pre-commit
pre-commit install
```

From then on, every `git commit` formats external links and fixes most lint issues in the staged files. If a hook
changes a file, the commit is aborted: review the changes, stage them with `git add`, and commit again. Errors that
cannot be fixed automatically are listed with file, line, and rule (e.g., `docs/index.md:12 MD013/line-length`).

### Checking all files

To check and fix all files at once, for example after a failed CI check, run:

```console
pre-commit run --all-files
```

To skip the hooks for a single commit, use `git commit --no-verify`. The CI checks still apply.

### Editor integration

The [markdownlint extension](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)
for VS Code reads `.markdownlint-cli2.yaml` and shows errors while typing.

### Common pitfalls

* Line length (MD013) cannot be fixed automatically; wrap long prose lines by hand. Lines in code blocks and tables are
  exempt.
* Do not start a wrapped line with `-`, `*`, `+`, or `1.`, as it would become a new list item.
* Indent content that belongs to a list item (paragraphs, code blocks) by 4 spaces. Otherwise, the list is split and
  its numbering restarts.
* Use headings instead of bold text on a line of its own (MD036).
* To disable a rule for a single line, add `<!-- markdownlint-disable-next-line MD013 -->` above it. Use this
  sparingly.
