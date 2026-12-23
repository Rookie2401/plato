# Plato: texts, rights and limits of this build

> Published on 22 December 2026. No work in it has been signed off by a rights reviewer or by a specialist in the text: the rights evidence and the known limits are stated here as they stand.

The reader's own page "Sources and limits", and "View sources" under each page, give each work's edition, transcription file, checksum, licence and changes. The full record is [data/SOURCES.json](../data/SOURCES.json); the licence text is [data/LICENSE.md](../data/LICENSE.md); the corrected readings are listed in [CORRECTIONS.md](CORRECTIONS.md).

## In short

- **Greek text of 36 works:** the transcription is from the Perseus Digital Library's repository PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit). Its README states: “Unless otherwise indicated, all contents of this repository are licensed under a Creative Commons Attribution-ShareAlike 4.0 International License.” The files used here carry no licence statement of their own. This reader's text files are offered under CC BY-SA 4.0.
- **Attribution:** Perseus Digital Library, Tufts University, https://www.perseus.tufts.edu/. Licence: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/.
- **Greek text only:** the reader adds no translation, commentary or apparatus.
- **Word tables:** nothing of a dictionary is part of this site. When a word is tapped, the reader fetches the Greek word tables for the words of its section from the GoLearn Language Store on Hugging Face (https://huggingface.co/datasets/GoLearn/language-store), folder `lexicon/el/word`, at the fixed revision `260e5c61ab17c8dd30837dc7ca9e5a2b09713c8b` (its manifest's SHA-256 `63f2ac0d6fd9be3abea0c449522916a962b9e324d438f8b2e846c209337a0fb5`); files once fetched are kept in the browser. The reader is also set to the store revision `24b7b982479578277329eb103245a65c08ff2794` for any other request to the store: it is the revision these word tables were made from; the reader is built so that reading and tapping make no request to it. This has been tested offline only, not against the hosted store. If the tables cannot be fetched, the word is not looked up and nothing is recorded.
- **Sources of the word tables** (the store's rights/el.md and the tables' own NOTICE.md): Wiktionary contributors, via kaikki.org, Ancient Greek tables (https://kaikki.org/dictionary/Ancient%20Greek/) and Modern Greek tables (https://kaikki.org/dictionary/Greek/: a small part of them, the Modern rows the reader uses when it reads these texts, is in the word files fetched at a tap, so a card can show a Modern Greek reading and then names these tables among its sources; the full Modern Greek tables of a word are fetched when its card's Variants panel or Go deeper is opened, or when reading a word needs a Modern row that the small part leaves out), CC BY-SA 4.0; MorphGNT (James K. Tauber and contributors, https://github.com/morphgnt/sblgnt), morphology CC BY-SA 3.0, over the SBL Greek New Testament (Society of Biblical Literature and Logos Bible Software), text CC BY 4.0; glosses from the Dodson, Abbott-Smith and Strong's lexicons, which the store's notice states are in the public domain. The reader works out its set of common words at each tap from the fetched MorphGNT rows. Each row stays under its source's licence.
- **Fonts:** EB Garamond and the other faces under `fonts/`, SIL Open Font License 1.1 (fonts/FONTS.md and the licence files beside it).
- **Print-verified corrections:** 3, each restoring the reading on the printed page where the transcription differed from it, marked in the text and listed in [CORRECTIONS.md](CORRECTIONS.md) with what its approval record says. The transcription files themselves are unchanged.

## Printed edition and rights

- The printed edition is John Burnet, Platonis Opera (Oxford, Clarendon Press). The project’s working record holds the publication years the transcription’s headers state (1903, 1905, 1910 and 1915, by work) and the editor’s death in 1928, from a cached catalogue record (the Internet Archive’s creator field). Later printings of the edition carry the publisher’s line “First published 1900” (volume 1), 1903 (volume 3), 1902 (volume 4) and 1907 (volume 5), read on 22 December 2026 from other scanned copies; for volume 2 the year 1901 comes from a bibliography and a catalogue record, not from the publisher’s line, and some library catalogues give other years. So the years in the headers are not all years of first publication. The printing the transcription was made from is not confirmed. This is the project’s own evidence, not legal advice; no lawyer has reviewed it, and whether the printed edition may be used in any particular country has not been decided.
- Transcription: The README of the transcription’s repository, PerseusDL/canonical-greekLit, states: “Unless otherwise indicated, all contents of this repository are licensed under a Creative Commons Attribution-ShareAlike 4.0 International License.” The files used here carry no licence statement of their own.
- Upstream revision: A project record of 20 December 2026 gives the 36 files as identical, line endings aside, to those at the repository’s commit 433ae4bf2352. A check of 22 December 2026 found the same: all 36 files equal those at that commit once line endings are made alike. Each file is also identified by its SHA-256. Since then the repository has changed these files; at its head on that day each carries its own statement, “Available under a Creative Commons Attribution-ShareAlike (CC BY-SA) license”, which the files used here do not have. The full commit id is in data/SOURCES.json.

## Statement of changes (as in the reader)

The Greek transcription is from the Perseus Digital Library’s repository PerseusDL/canonical-greekLit. Its README states: “Unless otherwise indicated, all contents of this repository are licensed under a Creative Commons Attribution-ShareAlike 4.0 International License.” The files used here carry no licence statement of their own. This reader’s text files are offered under the same licence, CC BY-SA 4.0. Changes: the transcription’s TEI XML was cut into Stephanus sections for this reader, with the editor’s deletions, supplements and gaps shown as [ ], ⟨ ⟩ and ⟨…⟩. In this reader, 3 places, 2 in Apology, 1 in Charmides: a reading of the transcription was corrected against the printed edition, where the two differed. No word of the other works was changed. Each corrected place is marked in the text and listed under “View sources” with the transcription’s reading, the printed reading, the section, its place in the printed edition and the scan, and in the correction log shipped with this reader (provenance/CORRECTIONS.md). These changes are not endorsed by the Perseus Digital Library.

## Limits

- This reader adds no translation, commentary or apparatus.
- The text has not been proofread against the printed edition as a whole. A sample was compared with page scans (183 places, 7,320 words). It found differences that are not corrected here: most are capital letters and punctuation, and a few are accents, breathings, editorial brackets, spacing, or speaker labels that the printed page does not have. No accuracy rate is claimed for the rest.
- The scans used may be of a different printing from the one transcribed; which printing was transcribed is not established.
- The speaker label that opens 29 of the works had been lost when the text was cut into sections; it was restored from the transcription.
- 17 speaker labels that the transcription has just before a section mark are shown at the start of the section that follows.
- In Alcibiades 1, at 115e, 128a, 128b and 133c, the brackets ⟨ ⟩ do not enclose the speaker labels, although the edition’s supplement, as the transcription marks it, includes them.
- Nothing here has been reviewed by a specialist.
- The use of the printed edition in any particular country has not been decided, and no lawyer has reviewed the rights evidence.
- The repository’s README also says: “You must offer Perseus any modifications you make.” The corrections made here have not yet been offered.
- The look-up of tapped words was measured against the hosted word tables in 29 sections (22 December 2026); for the rest of the text it has been tested on this computer only.
- The word tables this reader reads are its own corrected set: 5,595 rows that listed εἶεν, εἶμεν, εἶτε, εἶτον, εἴτην, εἴταν and εἶμες under about a thousand other verbs were left out, so that these words are shown under εἰμί.
- The word tables have no entry for εἶεν as the particle “well then”: where it stands so, a card can only show it as a form of εἰμί.
- A word that carries a second accent before an enclitic is looked up without its accents, and may be shown under the wrong form: εἶμέν at Statesman 268c is.
- Charmides: At 163c the transcription has a digit “1” before μετὰ τοῦ καλοῦ, at a page turn of the printed edition; the printed page has no numeral there. The digit is removed here and the place is marked; the transcription’s reading is kept beside it.
- Lysis: At 204a the transcription has a Latin letter “v” (in “vν”); it is shown as it stands, unresolved.

## Works

The edition of each work is given as the header of its transcription file states it. The header names no printing.

### Euthyphro (Εὐθύφρων)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg001.perseus-grc1`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Not resolved: the header gives the year 1905, the project’s catalogue labels the edition “Burnet, Oxford Classical Texts (1900–1907)”.
- Transcription file `tlg0059.tlg001.perseus-grc1.xml`, SHA-256 `18d27747f0ea8c3a43bd6862710db05cb3dbf1e17d8f8f2bda23ee715cf324bd`

### Apology (Ἀπολογία Σωκράτους)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg002.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Not resolved: the header gives the year 1905, the project’s catalogue labels the edition “Burnet, Oxford Classical Texts (1900–1907)”.
- Transcription file `tlg0059.tlg002.perseus-grc2.xml`, SHA-256 `2e8f6272407d286443970dc9b9ec469c9fc5a0746f0a28bc61c2fd5e1dd6eb67`
- Corrected reading, section 28d: ἀρούρης. ὴ αὐτὸν → ἀρούρης. μὴ αὐτὸν (pc-206 in CORRECTIONS.md)
- Corrected reading, section 18b: ὑστέρους. >ἐμοῦ → ὑστέρους. ἐμοῦ (pc-207 in CORRECTIONS.md)

### Crito (Κρίτων)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg003.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Not resolved: the header gives the year 1905, the project’s catalogue labels the edition “Burnet, Oxford Classical Texts (1900–1907)”.
- Transcription file `tlg0059.tlg003.perseus-grc2.xml`, SHA-256 `679b31d5edfdce602d5613a0a17c72b105ebdd5737d3b2003f6ed08ea8f9b3ac`

### Phaedo (Φαίδων)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg004.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Not resolved: the header gives the year 1905, the project’s catalogue labels the edition “Burnet, Oxford Classical Texts (1900–1907)”.
- Transcription file `tlg0059.tlg004.perseus-grc2.xml`, SHA-256 `784cdbdb9ecc6cc3003162530d7f7ac183ecc493b110566fbabf67f74d44274e`

### Theages (Θεάγης)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg017.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg017.perseus-grc2.xml`, SHA-256 `0b52bbca7fd5979dd36c906a121ad8d72ecc64031d3d875152b33cef7128ab88`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy V. Modern scholarship: Generally regarded as spurious

### Lovers (Ἐρασταί)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg016.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg016.perseus-grc2.xml`, SHA-256 `7349d579b3fe3e53e8c3167725ad01937139c6b6d4bee7af97777a70ba734100`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy IV. Modern scholarship: Generally regarded as spurious

### Theaetetus (Θεαίτητος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg006.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Transcription file `tlg0059.tlg006.perseus-grc2.xml`, SHA-256 `eb7ed432eca34c7ef2ef5aa79ac5ec35bdff329a3ef01e0709fcd152f1e4104a`

### Sophist (Σοφιστής)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg007.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Transcription file `tlg0059.tlg007.perseus-grc2.xml`, SHA-256 `e19e01365f3b9f12e956eebd25823f0c82a0b15f50b3ee2b475fd8a5092c0b75`

### Euthydemus (Εὐθύδημος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg021.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg021.perseus-grc2.xml`, SHA-256 `67f21ff651012c19247910fa924e47b1ae924232a619dcc7cab245de352cef19`

### Protagoras (Πρωταγόρας)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg022.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg022.perseus-grc2.xml`, SHA-256 `8a4fccb72c57f16423d113b9d4bad7b0ce196fb9690292979f5d6467bb742aee`

### Lesser Hippias (Ἱππίας ἐλάττων)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg026.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg026.perseus-grc2.xml`, SHA-256 `1ec067bd3a77a7c4088ae2b37fe16b5be749c29e8880a92ab5f966db9a8c41d0`

### Cratylus (Κρατύλος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg005.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Transcription file `tlg0059.tlg005.perseus-grc2.xml`, SHA-256 `b6858b1f332e68c93fc022add129acccf5b8352ba39b5db4328a44fa96dc351b`

### Gorgias (Γοργίας)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg023.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg023.perseus-grc2.xml`, SHA-256 `b8fb2d48d899134821a3d16f13519b18c68bfd6277aed8490008faff65404e2c`

### Ion (Ἴων)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg027.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Not resolved: the header gives the year 1903, the project’s catalogue labels the edition “Burnet, Oxford Classical Texts (1900–1907)”; the header gives volume 3, and the project’s print check read the work in volume 3, but the project’s rights record says volume 1.
- Transcription file `tlg0059.tlg027.perseus-grc2.xml`, SHA-256 `f724ea0c5340b0a88d3d7380cf4aa9faf85c176401742183a17a57a8ea660ed9`

### Philebus (Φίληβος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg010.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg010.perseus-grc2.xml`, SHA-256 `dc883beef5113dc0b53804d5f186a5267bdcb63e44c364b042b2f919957b14bf`

### Meno (Μένων)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg024.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Not resolved: the header gives the year 1903, the project’s catalogue labels the edition “Burnet, Oxford Classical Texts (1900–1907)”; the header gives volume 3, and the project’s print check read the work in volume 3, but the project’s rights record says volume 1.
- Transcription file `tlg0059.tlg024.perseus-grc2.xml`, SHA-256 `3e4e91a8fd65d0b407d3e9c9dc62861b733f23f1aabb4c5fbba74f8ea74fc536`

### Alcibiades 1 (Ἀλκιβιάδης αʹ)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg013.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg013.perseus-grc2.xml`, SHA-256 `b1c58a2e05215d8ef91a8f47d3b36ba64d42d2194c25e824c28503a3c4fec15d`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy IV. Modern scholarship: Authenticity disputed since Schleiermacher

### Alcibiades 2 (Ἀλκιβιάδης βʹ)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg014.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg014.perseus-grc2.xml`, SHA-256 `9250629e455d0f8d15a67f98d3a4b1a26e6b65033524c6ba6c044bfbbd5e7d4a`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy IV. Modern scholarship: Generally regarded as spurious

### Charmides (Χαρμίδης)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg018.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Not resolved: the header gives the year 1903, the project’s catalogue labels the edition “Burnet 1913 (OCT, vol. 3)”.
- Transcription file `tlg0059.tlg018.perseus-grc2.xml`, SHA-256 `3dd8ad82d7952e5cf2c5ab0bb705d59ab6d7443c5ea072744212a280e08cc09d`
- Corrected reading, section 163c: μὴ 1 μετὰ → μὴ μετὰ (pc-plato-charmides-163c in CORRECTIONS.md)
- Note: At 163c the transcription has a digit “1” before μετὰ τοῦ καλοῦ, at a page turn of the printed edition; the printed page has no numeral there. The digit is removed here and the place is marked; the transcription’s reading is kept beside it.

### Laches (Λάχης)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg019.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg019.perseus-grc2.xml`, SHA-256 `674bc6425d86ccb03fdbb632aa96728b23eaad77341b72787c57ada6ff1dc234`

### Lysis (Λύσις)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg020.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg020.perseus-grc2.xml`, SHA-256 `7f3ecad7b362e9fea8c97928a4a923a41d5e6982f0e3e2fca267e4f3c30624d9`
- Note: At 204a the transcription has a Latin letter “v” (in “vν”); it is shown as it stands, unresolved.

### Hipparchus (Ἵππαρχος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg015.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg015.perseus-grc2.xml`, SHA-256 `23dc268c0bdd41c68f632bb94c07c65096e29411a3e2be335e4a9c8a9a070eb7`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy IV. Modern scholarship: Generally regarded as spurious

### Menexenus (Μενέξενος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg028.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg028.perseus-grc2.xml`, SHA-256 `c3462af34af2b63845f908142a2f1cd91b9a32d3ffa3d8130f1d5a461c3cb7da`

### Statesman (Πολιτικός)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg008.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 1
- Transcription file `tlg0059.tlg008.perseus-grc2.xml`, SHA-256 `1f4da9d5b0e2c2318bb0214cb4c8ec301368a51547534805be82764e657ac1c8`

### Minos (Μίνως)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg033.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1915, volume 5.1
- Not resolved: the header gives the year 1915, the project’s catalogue labels the edition “Burnet 1914 (OCT, vol. 5)”.
- Transcription file `tlg0059.tlg033.perseus-grc2.xml`, SHA-256 `b649f2516cc62c80b8d1c8da6c4dc411f45b0e0408782d7891a7fc7f334c745d`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy IX. Modern scholarship: Generally regarded as spurious

### Republic (Πολιτεία)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg030.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 4
- Not resolved: the header gives the year 1905, the project’s catalogue labels the edition “Burnet 1902 (OCT)”.
- Transcription file `tlg0059.tlg030.perseus-grc2.xml`, SHA-256 `90e24f89d9636f745409bf4bce825892a72549089ee8922f35393468c358f1af`

### Laws (Νόμοι)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg034.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1915, volume 5.1
- Not resolved: the header gives the year 1915, the project’s catalogue labels the edition “Burnet 1907 (OCT)”.
- Transcription file `tlg0059.tlg034.perseus-grc2.xml`, SHA-256 `ba984558a04d286eca419b41fd1e09baf1bae73f299f8ce533750f2129051dc1`

### Epinomis (Ἐπινομίς)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg035.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1915, volume 5.2
- Not resolved: the header gives the year 1915, the project’s catalogue labels the edition “Burnet 1914 (OCT, vol. 5)”.
- Transcription file `tlg0059.tlg035.perseus-grc2.xml`, SHA-256 `3d28a302b056370c3397a9cbdc0f1d896621d63774beff2c6388ff449f55616f`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy IX. Modern scholarship: Attributed in antiquity to Philip of Opus (D.L. 3.37)

### Timaeus (Τίμαιος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg031.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 4
- Transcription file `tlg0059.tlg031.perseus-grc2.xml`, SHA-256 `e0c4cb6d7409e89e199e19f49f39741ceb1b77d05144855a7004c535fe3803b2`

### Critias (Κριτίας)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg032.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 4
- Transcription file `tlg0059.tlg032.perseus-grc2.xml`, SHA-256 `1ec036ea314f614d2c646e708e9aafbc915fd67cc51be3fb127abf18fc44c49a`

### Parmenides (Παρμενίδης)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg009.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg009.perseus-grc2.xml`, SHA-256 `aaaccc242bd7de2837187204a12cbce04e211f7c02e4bacfe57ae3eca00ee56f`

### Symposium (Συμπόσιον)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg011.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg011.perseus-grc2.xml`, SHA-256 `ebd781204d62f178d9f52f0c3a8963405988a14ab9a67c4a6f226aebfca58fcf`

### Phaedrus (Φαῖδρος)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg012.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1910, volume 2
- Transcription file `tlg0059.tlg012.perseus-grc2.xml`, SHA-256 `a52419221ff5de00680924bf34fdac9591e52f8c10ea2fb6c57cbf3274f0bb26`

### Greater Hippias (Ἱππίας μείζων)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg025.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1903, volume 3
- Transcription file `tlg0059.tlg025.perseus-grc2.xml`, SHA-256 `c23665a372cd6a863438ed4fa8dc38f7219317996671c05b2b66fb6de0bcae85`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy VII. Modern scholarship: Authenticity disputed

### Letters (Ἐπιστολαί)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg036.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1915, volume 5.2
- Not resolved: the header gives the year 1915, the project’s catalogue labels the edition “Burnet 1914 (OCT, vol. 5)”.
- Transcription file `tlg0059.tlg036.perseus-grc2.xml`, SHA-256 `b4c59235d3705c83ab25884bf52eca92afb1b8d951dbf9ed72ddc7e12c29371a`
- Attribution (the project's catalogue note; not a finding of authorship): Transmitted among Plato’s works (Thrasyllus, tetralogy IX). The authenticity of the individual letters is disputed (VII and VIII are the most often defended); they are kept here by traditional attribution.

### Cleitophon (Κλειτοφῶν)

- CTS URN: `urn:cts:greekLit:tlg0059.tlg029.perseus-grc2`
- Edition, as the header states it: John Burnet, Platonis Opera, Oxford, Clarendon Press, 1905, volume 4
- Transcription file `tlg0059.tlg029.perseus-grc2.xml`, SHA-256 `5660346cff4afa07917b5939afb5a8537dcb7de5f31f53bb488a93b991a11054`
- Attribution (the project's catalogue note; not a finding of authorship): Thrasyllus, tetralogy VIII. Modern scholarship: Authenticity disputed
