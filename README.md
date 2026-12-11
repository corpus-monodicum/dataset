# Corpus Monodicum Dataset

This README is for researchers and developers who want to read, cite or process the edition data. It says what the dataset contains, where to start, how the music is encoded, and how the conventions of the printed edition show up in the data.

Corpus Monodicum (CM) is a digital edition of medieval monophonic chant, transmitted in manuscripts in different medieval notations. The edition covers tropes, sequences, songs, liturgical plays and chants of the Ordinary of the Mass (Kyrie, Gloria, Credo, Sanctus, Agnus Dei), and is funded by the Akademie der Wissenschaften und der Literatur Mainz.

This dataset is a complete, self-contained copy of the published edition data. It contains:

- **6,970 chants**, each transcribed syllable by syllable and neume by neume from its manuscript, with the text, comments and variant readings, plus the metadata of the chant (genre, feast, folio, editors).
- **117 sources**: the manuscripts that transmit the chants, with library, shelfmark, dating, place of origin, links to digital images (IIIF) and a written description.
- **Notation documentations** of selected manuscripts: how the neume signs of a manuscript correspond to the transcription (`notation/` folder of a source): a Markdown text, the table of the neume patterns as an SVG image (`patterns/patterns.svg`), and the HTML page of corpus-monodicum.de. Photos of the manuscripts are not part of the dataset because the image rights are unclear: the HTML page shows the manuscript lines from the IIIF servers of the libraries where it could determine the page, and a notice where it could not.
- **Transcription equivalents** of those manuscripts, as data (`<source>.annotations.json`): the table that assigns a reference number to each neume pattern, and the marked line regions on the manuscript pages with the neume signs found in them, linked to the chants. The data are not images; they refer to the images of the libraries by IIIF.
- **Contributors**: everybody who worked on the data, with roles and the sources they are credited for.

The edition is made with Monodi, the project's editing software. Everything that Monodi stores is kept here unchanged in JSON files (*lossless*). The same data also exist in two standard formats for tools that do not know Monodi:

- **TEI** (Text Encoding Initiative, the standard for describing texts and manuscripts): one file per source, describing the manuscript (`msDescription`).
- **Static pages** (`index.html`): a page for every source (its metadata as a table, its description, its chants) and for every chant (its metadata, then its notation as an SVG picture), all linked, without script; open `index.html` in a browser.
- **MEI** (Music Encoding Initiative, the standard for encoding music notation, here with its neumes module): one file per chant, containing the metadata header and the transcribed music.

In this text, a *source* is a manuscript, identified by its *siglum* (short name, for example `Ex 1`), a *document* (or *chant*) is one chant as transcribed from a source, and a *neume* is a note sign of medieval chant notation (a single note or a group of notes sung on one syllable). Monophonic means one melodic line without accompaniment. The version of the dataset is in `dataset.json` and `CITATION.cff`.

The printed edition and the digital edition agree on the edition corpus; supplements may appear in the digital edition that the print does not contain.

## About the project

The Corpus monodicum (CM) is a long-term research project of the [Academy of Sciences and Literature | Mainz](http://www.adwmainz.de/projekte/corpus-monodicum-die-einstimmige-musik-des-lateinischen-mittelalters-gattungen-werkbestaende-kontexte/informationen.html) within the research programme of the Union of the German Academies of Sciences and Humanities. Its duration is 16 years (2011 to 2026).

The project is dedicated to the research and edition of historically significant, editorially largely untapped holdings of monophonic music of the European Middle Ages with Latin texts. Its aim is to lay a philologically secure foundation for further research into the formative phase of European music, and so to remove one of the greatest deficits in musicological medieval studies.

The edition is published at the Center for Philology and Digitality (ZPD) of the University of Würzburg under the direction of the music historian [Andreas Haug](https://www.musikwissenschaft.uni-wuerzburg.de/team/haug-andreas-prof-dr/) and the computer scientist [Frank Puppe](https://www.informatik.uni-wuerzburg.de/is/mitarbeiter/puppe-frank/). The project's workplace is the [Institute for Music Research](https://www.musikwissenschaft.uni-wuerzburg.de/startseite/) of the University of Würzburg.

The digital edition corpus of the whole project comprises annotated transcriptions of around 5,000 chants or chant complexes of various genres (Kyrie, Gloria, Sanctus, Agnus, tropes, sequences, songs and plays) with texts in Latin, from over 200 mostly handwritten sources of the 12th to 16th centuries of English, Norman, French, German, Italian, Aquitanian and Catalan origin.

This dataset holds 6,970 chants from 117 sources, each with at least one transcribed chant, dated from the 10th to the 16th century. The chants by genre (field `gattung1` of the document metadata; the values are German terms of the data):

| `gattung1` | Meaning | Chants |
|---|---|---:|
| Sequenz | sequence | 2,339 |
| Spiele-Passus | passage of a liturgical play | 1,403 |
| Tropus | trope (addition to a chant of the Mass) | 921 |
| Kyrie | chant of the Ordinary of the Mass | 602 |
| Gloria | chant of the Ordinary of the Mass | 451 |
| Sanctus | chant of the Ordinary of the Mass | 402 |
| Antiphon | antiphon | 389 |
| Agnus | Agnus Dei, chant of the Ordinary of the Mass | 312 |
| Ite missa est | dismissal of the Mass | 65 |
| Lied | song | 45 |
| Credo | chant of the Ordinary of the Mass | 19 |
| Benedicamus | Benedicamus Domino, dismissal chant | 17 |
| Requiescant |  | 4 |
| Humiliate vos |  | 1 |

## Where to start

- `index.html` (open it in a browser) links every source, chant and file: the pages are a static walk through the dataset.
- `docs/STRUCTURE.md` explains every file and folder.
- `sources/index.csv` lists all sources with their main metadata; open it in a spreadsheet program to browse.
- `sources/<source>/<source>.tei` describes one manuscript (TEI).
- `sources/<source>/documents/<document>/` holds one chant: `<document>.mei` (MEI, if present), and the complete Monodi data in `<document>.meta.json` (metadata) and `<document>.notes.json` (music text, comments, readings).
- `docs/CONTRIBUTORS.md` names everybody who contributed, with roles and the sources they are credited for.
- `docs/mapping/` holds the specification that decided which field goes where, with the lists of persons, roles and credits.
- `dataset.json` records version, time, tool versions, counts and anything that could not be generated.

`<source>` is the siglum with spaces replaced by `_` (`Ex 1` becomes `Ex_1`); accents and umlauts are kept (`Mü_5539`). File names repeat the siglum of the source and the ID of the document, so a file stays identifiable outside its folder. `.tei` and `.mei` files are XML.

## Encoding

The encoding of the edition data is based on the format of the [Music Encoding Initiative (MEI)](https://music-encoding.org/projects/corpus-monodicum.html), in which Corpus monodicum participates.

A chant is one MEI 5.0 file. Its `meiHead` holds the metadata, its `music` element the transcription: a chant is divided into parts (`section`), a part into manuscript lines (`sb` and `staff`), a line into syllables (`syllable`, text in `syl`), a syllable into neumes (`neume`, notes written together) and a neume into notes (`nc`, with pitch name `pname` and octave `oct`). Oriscus, quilisma, strophicus and liquescence are empty child elements of the note. Folio changes are `pb`, clef changes `clef`, comments `annot`.

The lossless `<document>.notes.json` file has an internal terminology: a `RootContainer` holds parts (`FormteilContainer`), a part holds manuscript lines (`ZeileContainer`), a line holds syllables (`Syllable` with `text` and `endsWord`) and the marks `LineChange` and `FolioChange`. The notes of a syllable are nested in `spaced` (one entry per neume), `nonSpaced` and `grouped`; a note has `base` (pitch letter A to G), `octave`, `noteType` (`Normal`, `Flat`, `Natural`, `Strophicus`, `Oriscus`, `Quilisma`) and `liquescent`. `comments` point to the notes they refer to by `startid` and `endid`.

## Reading the data: conventions of the edition

The conventions below are the rules for readers (*Hinweise zur Benutzung des Bandes*) of the printed volume *Tropen zu den Antiphonen der Messe aus Quellen deutscher Herkunft* (Corpus monodicum, division II, volume 2, ed. Andreas Haug, Isabel Kraft and Hanna Zühlke, Basel: Schwabe, 2019). They say how the editors transcribed texts and melodies. A volume for another genre may add rules of its own; where they differ, the notes of that volume decide.

### Where the parts of the printed edition are

| In the printed edition | In this dataset |
|---|---|
| Edition unit (*Editionseinheit*, numbered): one trope element or a trope complex of several elements for the same primary chant, the chant of the Mass that the trope belongs to | The closest unit is the document (chant). `additionalData.Bezugsgesang` holds the document ID of the primary chant where recorded |
| Place of origin and siglum of a source | Folder `sources/<source>/`, fields `quellensigle` and `quelle_id` |
| Folio and line of the source | `foliostart`, `zeilenstart` (and `Endseite`, `Endzeile`); they are part of the document ID, for example `Aa 13-119-8` |
| Text incipit, reference to the edition *Corpus Troporum* (CT) | `textinitium`, `bibliographischerverweis` |
| Page or column change `\|\|`, line change `\|` of the source | `FolioChange`, `LineChange` in the notes file; `pb`, `sb` in MEI |
| Critical apparatus: lemma, bracket `]`, comment | A comment in `comments` of the notes file. Its `Bracket` part is the lemma bracket: the passage commented on stands before it, the comment after it (`annot` in MEI) |
| Critical report, *The sources* (description of a manuscript) | `<source>.description.md` |
| Critical report, *The notations* (notation documentation) | `notation/` folder of the source (see above) |

### Text

- The text follows the source; deviations are recorded in the apparatus. The use of u and v and of e and ę (e caudata) follows the source; J and j are always written I and i.
- Abbreviations are resolved in the spelling of the manuscript. An unambiguous resolution is silent, any other stands in angle brackets ⟨ ⟩. "Iesus" and "Christus" are always written out.
- Proper names, the beginning of trope elements and of incipits, and the beginning of a text after a change of speaker are capitalised. Rubrics (the red instructions of the manuscript) are in capitals; the text of the primary chant is in small capitals in print.
- An omission that the source intends (such as a psalm verse assumed to be known) is not supplied but shown by `...`. Editorial supplements stand in ⟨ ⟩, editorial omissions in ⟨...⟩.
- Prose texts are divided into cola and commata, verse texts into verse lines. The initials and punctuation of the manuscript are not reproduced.

### Melody

- The neume shapes of the manuscript are not reproduced. They are read for the melodic information they carry and transcribed into one uniform modern notation. Which sign of the manuscript stands for which transcription is documented per source in its notation documentation (*transcription equivalents*).
- Pitch comes from the line diagram of the manuscript and is written as single note heads without durations. On the five-line staff, the second line from below is the tone G of the Guidonian system; tone letters are Γ A B/H C D E F G a b/h c d e f g aa. The data store the letter (`base`) and the octave.
- *Tone groups*: the manuscript writes tones as graphically connected or separate groups; the transcription shows the groups by horizontal space between them and the connection inside a group by a slur.
- Accidentals are reproduced as set in the source and never added (`Flat`, `Natural`). Special signs are strophicus (`Strophicus`), oriscus (`Oriscus`) and quilisma (`Quilisma`); liquescence (a softened ending of a tone, flag `liquescent`) has a sign of its own in print, with a fixed or an undetermined pitch.
- The numbers of the transcription equivalents follow the way neume signs are built from single strokes: 10 is a single tone (10a high, 10b low); 20 and 40 are two-tone groups (falling, rising) written connected, 30 and 50 three-tone groups written unconnected; 11 to 13, 21 to 24, 31, 41 to 44 and 51 to 53 are the longer signs derived from them; a plus sign (10+) marks an augmentative and a minus sign (20−) a diminutive liquescence; 60 is the strophicus, 70 the oriscus, 80 the quilisma. A reference like `3v/5` is folio 3 verso, system 5.

### Editorial signs and abbreviations of the printed edition

Texts quoted from the print (descriptions, comments) keep these signs.

| Sign | Meaning |
|---|---|
| `⟨ ⟩` / `⟨...⟩` | editorial supplement / editorial omission |
| `...` | omission in the source |
| `]` | lemma bracket of the apparatus: reading of the edition before it, reading of the source after it |
| `[ ]` | emendation (in the inventory of a source description) |
| `*` | text incipit only, in the source (in the inventory of a source description) |
| `\|\|`, `\|` | page or column change, line change of the source |
| `~~~` | melodic trope (in the inventory of a source description) |

| Abbreviation | Meaning |
|---|---|
| CT | *Corpus Troporum*, the edition of tropes that CM refers to |
| KB | *Kritischer Bericht*, the critical report of a volume |
| AMS | *Antiphonale missarum sextuplex* |
| AH | *Analecta hymnica medii aevi* |
| MMMA | *Monumenta monodica medii aevi* |
| RISM | *Répertoire International des Sources Musicales* |
| BSA | Bruno-Stäblein-Archiv |
| Intr., Off., Com., R. | Introitus, Offertorium, Communio, Responsorium |
| Tr | Tropus (trope) |
| o.N. | ohne Notation (without notation) |
| p, pp | paroxytonic, proparoxytonic (accent on the second or third syllable from the end) |
| f., Bl., v | folio, leaf, verso |

### Descriptions of sources and notations

A source description (`<source>.description.md`) has these parts: layout and foliation; writing space, notation and script; decoration and binding; contents (all feasts and chants, with rubrics, text incipits and, for tropes, the primary chant); origin and history; contextual sources (further manuscripts that show the chant practice of the place); models; literature. A notation documentation (`notation/<source>.notation.md`) has: division of the writing space; text lines and staves; colouring and clefs of the lines; custodes; the table of transcription equivalents; the sign inventory with sample references.

## Not generated

- `ds.document_landing`: 4 printed IDs occur more than once (8 documents), so these documents have no permanent path and no page; first: Ma 289-140v-2, PaA 135-152a-23, Pad 1340-163-6a, Pad 1340-163-6b
- `ds.document_page`: 7 chant pages have no picture (the chant has no notes, or the drawing failed)

## Integrity

`checksums.sha256` lists a SHA-256 checksum for every other file.

## Disclaimer

The scripts of the data workflow (CM-hub) and the editing software (Monodi, NeumeDocs) were written with the help of Claude, a large language model (LLM) by Anthropic.

## Licence

See `LICENSE.txt`.
