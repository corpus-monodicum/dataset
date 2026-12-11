# Structure of this dataset

This file explains every file and folder of the dataset. It is generated from the `dataset:` block of `docs/mapping/metadata-mapping.yml`, a copy of which is part of this dataset.

`{source_id}` is the siglum of a source (the short name of a manuscript, for example `Ex 1`) with spaces replaced by `_` (`Ex_1`); letters with accents and umlauts are kept (`Mü 5539` becomes `Mü_5539`). `{document_id}` is the ID of a chant in the same form. Names with a trailing `-2`, `-3` mark IDs that were otherwise identical.

The table lists every file and folder that this dataset can contain. A file marked `no` under Required is written only if its data exist (for example a source without a notation documentation has no `notation/` folder).

| Path | Required | Lossless | Purpose |
|---|---|---|---|
| `README.md` | yes | no | Entry point: content, structure, how to cite, licence, version |
| `docs/STRUCTURE.md` | yes | no | Explanation of every file and folder of this structure |
| `docs/CONTRIBUTORS.md` | yes | no | Everybody who contributed, with roles, periods and the sources they are credited for |
| `LICENSE.txt` | yes | no | Licence text or reference; without a confirmed licence the dataset is not for publication (rules.licence_gate) |
| `CITATION.cff` | no | no | Citation hint in machine-readable form (Citation File Format) |
| `dataset.json` | yes | no | Version, creation time, tool versions, counts (sources, documents), status, anything not generated |
| `checksums.sha256` | yes | no | SHA-256 checksum of every file, for integrity checks |
| `docs/mapping/metadata-mapping.yml` | yes | no | Copy of the specification used, so the dataset stays understandable without access to the repository |
| `docs/mapping/people.csv` | yes | no | Contributing persons, periods and roles (without e-mail addresses) |
| `docs/mapping/roles.csv` | yes | no | Roles and how they are used in the headers |
| `docs/mapping/credits.csv` | yes | no | Who is credited for which source and category of chants, with the status of each row |
| `sources/index.csv` | yes | no | One row per source with the most important metadata, for quick filtering |
| `sources/{source_id}/` | yes | no | Folder of one source; name = siglum as slug |
| `sources/{source_id}/{source_id}.meta.json` | yes | yes | All metadata of the source in the Monodi format; the long texts are in the description and notation files |
| `sources/{source_id}/{source_id}.tei` | no | no | Manuscript description as TEI msDescription, with the people credited for this source |
| `sources/{source_id}/{source_id}.source.mei` | no | no | Manuscript description as a MEI header file (`meiHead` with the manuscript as `manifestation`, empty `music`), written instead of or next to the TEI file when the option `--source-format mei` or `both` is chosen |
| `site/site.css` | no | no | Style sheet of the static pages (written with the option --site) |
| `index.html` | no | no | Entry page of the static pages: the sources in a table and links to the documentation files; open it in a browser |
| `site/by-library.html` | no | no | The table of sources of the start page, ordered by library (one page per order: sorting without a script) |
| `site/by-date.html` | no | no | The table of sources of the start page, ordered by date (the century and the part of it, read from the dating text) |
| `site/by-chants.html` | no | no | The table of sources of the start page, ordered by number of chants |
| `site/fonts/CrimsonText-Regular.ttf` | no | no | Crimson Text, the font of the notation text in the pictures of the static pages (SIL Open Font Licence) |
| `site/fonts/CrimsonText-Italic.ttf` | no | no | Crimson Text italic, see CrimsonText-Regular.ttf |
| `site/fonts/CrimsonText-Bold.ttf` | no | no | Crimson Text bold, see CrimsonText-Regular.ttf |
| `site/fonts/OFL-CrimsonText.txt` | no | no | Licence text of the font Crimson Text (SIL Open Font Licence 1.1) |
| `sources/{source_id}/index.html` | no | no | Page of a source: its metadata as a table (with its permanent w3id address and a link to the online edition), its description, its chants in a table and links to its files |
| `sources/{source_id}/notation/index.html` | no | no | The notation documentation of the source inside the static pages: with navigation and style sheet, the table of neume patterns and the manuscript lines |
| `sources/{source_id}/documents/{document_id}/index.html` | no | no | Page of a chant: its metadata as a table, then its notation as an inline SVG, links to its files and to the neighbouring chants |
| `d/{permanent_path}/index.html` | no | no | Landing page of the permanent address `https://w3id.org/cm/<permanent path>` printed as QR code in the volumes, one per path of the path table, former paths included: offers the static page of the chant and the CM Viewer of the online edition (links to the entry pages of the path), and a small script keeps the reader's choice in local storage and forwards at once the next time; the page of a former path names the main path. A path whose chant is not in the dataset gets a notice page (not published yet) with no targets instead; a printed ID that several chants share gets no page and is named in the build report (written with the option --site, state 2026-12-09) |
| `d/{permanent_path}/viewer/index.html` | no | no | Entry page `<permanent path>/viewer` of a chant: forwards at once (meta refresh, plus a visible link) to the CM Viewer, document_base_uri plus the UUID; no script (written with the option --site, state 2026-12-09) |
| `d/{permanent_path}/dataset/index.html` | no | no | Entry page `<permanent path>/dataset` of a chant: forwards at once (meta refresh, plus a visible link, relative) to the static chant page of the dataset; no script (written with the option --site, state 2026-12-09) |
| `d/{permanent_path}/{permanent_path}.ttl` | no | no | The chant as RDF in Turtle, next to its landing page: the subject is the permanent address `https://w3id.org/cm/<permanent path>`; the UUID and the printed ID are `dcterms:identifier`, the portal IRI `http://monodicum/<UUID>` is `owl:sameAs`, the source is `dcterms:isPartOf`, and every non-empty field of the metadata JSON is a fact in the vocabulary of the portal (`http://monodicum/document<Field>`; the keys of `additionalData` as `http://monodicum/<key>`). Written for the main path of every chant that has a page (not for former paths, duplicated printed IDs or unpublished chants), with the option --site (state 2026-12-09; the vocabulary decision is open: docs/SPEC-QR-PERMALINKS.md, open point 5) |
| `d/{permanent_path}/{permanent_path}.jsonld` | no | no | The same facts as the Turtle file `<permanent path>.ttl`, as JSON-LD (valid JSON with a `@context` that defines the prefixes; state 2026-12-09) |
| `d/{permanent_path}/{permanent_path}.mei` | no | no | A copy of the MEI file of the chant (`ds.document_mei`) in the folder of its permanent path, so that the w3id rules can name it from the permanent path alone (`https://w3id.org/cm/<permanent path>.mei` and the answer to `Accept: application/mei+xml`); the page path of the original, `sources/<source>/documents/<name>/<name>.mei`, cannot be derived from the permanent path. Written for the main path of every chant that has a page and a MEI file (not for former paths, duplicated printed IDs or unpublished chants), with the option --site (ticket timeipert/CM-hub#77, state 2026-12-09) |
| `sources/{source_id}/{source_id}.ttl` | no | no | The source as RDF in Turtle, next to its page: the subject is the permanent address `https://w3id.org/cm/s/<source path>`; the UUID and the siglum are `dcterms:identifier`, the portal IRI `http://monodicum/<siglum with + for spaces>` is `owl:sameAs`, and every non-empty field of the metadata JSON that stays in it is a fact (`http://monodicum/source<Field>`); the long texts and the list of external files are not facts of the file (state 2026-12-09) |
| `sources/{source_id}/{source_id}.jsonld` | no | no | The same facts as the Turtle file of the source, as JSON-LD (state 2026-12-09) |
| `404.html` | no | no | Notice page of the published site (GitHub Pages serves it for every address without a page): the document is not part of the published dataset (state 2026-12-09), with a link to the start page of the dataset (written with the option --site) |
| `sources/{source_id}/{source_id}.description.md` | no | yes | Source description as Markdown (the field `beschreibung`) |
| `sources/{source_id}/notation/{source_id}.notation.md` | no | yes | Notation documentation as Markdown (the field `notationsdokumentation`); its images are the files next to it. If the annotations file of the source exists, the links to the picture sheets are removed and a line names that file |
| `sources/{source_id}/notation/{source_id}.images.json` | no | no | Provenance of each image of the notation documentation: file, checksum, what it shows, the source with its library and IIIF manifests, and the rights statement of the library |
| `sources/{source_id}/notation/{source_id}.annotations.json` | no | no | Transcription equivalents of the manuscript as data, in the format of the tool (`cm-manuscript-export`): the table of neume patterns with their reference numbers, the line regions with polygons on the manuscript pages, the neume signs marked in them with their links to chants, and the IIIF manifest. No images |
| `sources/{source_id}/notation/{source_id}.notation.html` | no | no | The notation documentation as the HTML page of corpus-monodicum.de (patterns table and manuscript lines). The photos of the manuscript lines are not delivered (unclear image rights): the page shows them from the IIIF server of the library where the page could be determined, and a notice otherwise |
| `sources/{source_id}/notation/{asset}` | no | no | Images of the notation documentation that are part of the dataset: `patterns/patterns.svg` (table of the neume patterns, SVG, no photo); the Markdown links point to it. Photos of manuscripts are not part of the dataset |
| `sources/{source_id}/{source_id}.iiif.json` | no | no | List of the IIIF manifests of the source |
| `sources/{source_id}/documents/{document_id}/` | yes | no | Folder of one document; name = document ID |
| `sources/{source_id}/documents/{document_id}/{document_id}.mei` | yes | no | The chant as MEI, with a metadata header and the people credited for this chant |
| `sources/{source_id}/documents/{document_id}/{document_id}.meta.json` | yes | yes | All metadata of the document in the Monodi format |
| `sources/{source_id}/documents/{document_id}/{document_id}.notes.json` | yes | yes | Music text, comments and readings in the Monodi format |

Lossless files (`*.meta.json`, `*.notes.json`) hold the data exactly as Monodi stores it. The TEI and MEI files are views of the same data in standard formats.

Check integrity with `sha256sum -c checksums.sha256` (run it inside this folder).
