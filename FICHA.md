# Ficha — PowerBI-SVG

> Ficha of this repo. Its experto (`.claude/agents/experto.md`) reads it on every PR.
> Maintained with the maintainer's internal rules.
> The parent tool or the maintainer approves it in the `Aprobada:` line: the date first, then an optional
> parenthesis with who approved. Changing the ficha requires a new approval.

## Qué es

- **What it builds and for whom:** the free public gallery of SVG measure visuals for Power BI (a DAX measure that returns a `data:image/svg+xml` image, drawn by the native Image visual), with PBIP packages that csalcedodatabi.com/recursos/galeria-svg/ links to for download.
- **Role** (`repo-roles`): published output (not a tool).
- **Public/private twin:** the website repo that builds the gallery pages; this repo only hosts the published files.

## Norte

- **Current plan:** keep every published download working and grow the gallery one package at a time. Each visual is `<Folder>/` with `README.md`, the loose `<slug>.dax`, `pbip/<Folder>.pbip` on the Contoso-Retail master, `preview.png`, `card.png` and `<Folder>.zip`. New visuals since 2026-12-22 are bilingual: pages «Thank You!!» (first), «Español» and «English», each measure with its ` ES` twin.
- **What this repo is NOT:** not where visuals are designed or built; not a tool with code to release; not a place for client data; not for custom visuals (only DAX and the native Image visual).

## Zonas protegidas

What is not touched without a plan step that names it:

- Folder names and file paths of published packages (`<Folder>/<Folder>.zip`, `<Folder>/*.dax`, `preview.png`, `card.png`) — the website and its gallery data link to them by raw URL; a rename breaks a download.
- Measure names inside the published `.dax` and PBIP models — readers copy them by name from the README.
- `README.md` gallery and each folder's `preview.png` / `card.png` — enforced by `tools/check-package.ps1`.
- Data in any package: Contoso-Retail master only; no client data, local disk paths, secrets or `.pbi/cache.abf`.

## Capa y feedback

- **Node layer** (ADR 0023): none.
- **Feedback skill:** none (problems with the tools that build the visuals go through those tools' own feedback skills).

## Check y experto

- **Required CI check:** none (published-output repo, no ruleset). The experto runs the package check locally instead.
- **Test suite:** `pwsh -NoProfile -File tools/check-package.ps1 <Folder>` for every package folder the PR adds or changes.
- **Runner:** GitHub (public repo); none in use.
- **Formato de tag:** none (published output, no releases).
- **Experto:** `.claude/agents/experto.md`
- **Directory plugin?:** no
- **Visible parts Cristóbal approves:** new visuals and their screenshots (he sees them open in Power BI Desktop); a repackaging or a README fix of an existing visual does not need his OK.

## Aprobación

Aprobada: 2026-12-22 (AI-Factory)
