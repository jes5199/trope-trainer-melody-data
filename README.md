# TropeTrainer 2–6: XML data files

Every XML data file shipped with **TropeTrainer** (Kinnor Software, defunct), copied verbatim from one
release of each major version: 2.2 (demo), 3.2, 4.1, 5.0 and 6.0 (two builds, 6.0.422 and 6.0.428).
The centrepiece is the cantillation (trope) **melody definitions** (`tropedef*.xml`). Alongside them are
the program's other XML files: trope-mark names, the reading calendar, the tutor's lesson index and the
help index.

The files are exactly as the program ships them. They are not edited, reformatted or decoded, and CRLF
line endings are kept (`.gitattributes` stops git converting them). Non-XML parts of the program are not
here: no code, binaries, encrypted text databases, audio or fonts.

## The melodies and where they come from

**[TropeTrainer-provenance-corrected.pdf](TropeTrainer-provenance-corrected.pdf)** is a 27-page study of
the melodies in these files: *The melodies of TropeTrainer: sources, teachers and variants behind all 79
styles* (Trope Kadma, 23 December 2026, built on this repository at commit `a018e1c`). It covers:

- **a catalogue of all 79 version 6 styles** (pp. 7–17), in file order and grouped by reading (Torah,
  Haftarah, High Holidays and blessings, Esther, the other scrolls and Tehillim), each with the source
  and teachers it is credited to and an evidence label (cited, credit, match, label, variant, open or
  conflict);
- **how variants work** (pp. 4–5): styles that share their notes and differ only in which verses switch
  melody, and the edits that style names leave out;
- **two case studies** (pp. 2–3): the Syrian Tehillim setting that carries a Spanish-Portuguese credit,
  and Yerushalmi and Schubert;
- **a register of 47 outside sources** (pp. 18–21): books, teaching charts, archives and recordings;
- **a verification script** (p. 22) that rechecks the version 6 comparisons against these files;
- **the earlier builds** (pp. 23–27): how the 75 TT5 styles became 79, the Gaster Tehillim copy back to
  the 2002 demo, which credits changed between versions, and a correction about the disputed 5.1.377
  melody menu.

Note for the script on p. 22: it looks up each file's checksum line in this README. The lines in
[SHA-256](#sha-256) are in `sha256sum` format, with **two** spaces between checksum and path.

## What is here

| folder | release | program version | source |
|---|---|---|---|
| `2.2.113-demo/` | TropeTrainer 2.2 demo | 2.2.0.113 | kinnor.com demo download (Wayback Machine, 2002) |
| `3.2.166/` | TropeTrainer 3.2 retail CD | 3.2.0.166 | Internet Archive, 2005 CD image |
| `4.1.196/` | TropeTrainer 4.1 | 4.1.0.196 | kinnor.com installer download (Wayback Machine, 2007) |
| `5.0.356/` | TropeTrainer 5.0 retail CD-ROM | 5.0.356.0 | Internet Archive, 2011 CD-ROM image |
| `6.0.422/` | TropeTrainer 6.0 Standard CD | 6.0.422.1 | Internet Archive, 2017 CD-R image |
| `6.0.428/` | TropeTrainer 6.0 Deluxe program folder | 6.0.428.1 | Internet Archive, zip of an installed copy |

Each folder mirrors the original layout. `Encodings/` is the program's data folder
(`C:\ProgramData\Kinnor Software\Trope Trainer\Encodings\` in version 6). `Help-TT6/` is the `Help-TT6`
folder inside the version 6 program directory, and `TT5Help/` is TT5's help folder (`TT5Help` is the
folder name its help viewer is set up to read). Details of each source are in
[The original sources](#the-original-sources).

## Files and checksums

### TropeTrainer 6

| file | 6.0.422 bytes | 6.0.428 bytes | what it is | 6.0.428 vs 6.0.422 |
|---|---:|---:|---|---|
| `Encodings/tropedef.xml` | 1,779,506 | 1,779,521 | Melody definitions for Torah, Haftarah, High Holidays and the blessings: 67 `<TROPEDEF>` styles | one line differs (Sephardic - Moroccan - Casablanca, see [How the releases differ](#how-the-releases-differ)) |
| `Encodings/tropedef megillot.xml` | 434,294 | 476,943 | Melody definitions for the Megillot (Esther, Eichah, Ruth / Koheles / Shir Hashirim): 11 styles | one style extended (Esther Binder - JTS with Jacobson extras, see [How the releases differ](#how-the-releases-differ)) |
| `Encodings/tropedef Tehillim.xml` | 19,861 | 19,861 | Melody definition for Tehillim (Psalms): 1 style | identical |
| `Encodings/tropenames3.xml` | 60,749 | 60,749 | Names of each trope mark in each naming tradition (Latin and Hebrew); the `ENCODING` attribute of a melody picks one of these traditions | identical |
| `Encodings/sedrot.xml` | 233,463 | 233,760 | The reading catalogue: 95 `<READING>`s (parashot, holidays, megillot, demos) with their Torah options, aliyah verse ranges, triennial cycles, maftir and haftarah options | 3 changes: a Sephardic Vayishlach haftarah range (HOS11:7-12:14 → 12:12), a renamed Shabbat Chanukah + Rosh Chodesh haftarah, and Ha'azinu triennial Maftir options added |
| `Encodings/custom sedrot.xml` | 36 | 129 | User-defined custom readings. The 6.0.422 file is the empty list the installer ships (dated 2016-05-05). The 6.0.428 file holds one custom reading ("schma", DEU6:4-7:1) left by whoever made that archive | differs (see left) |
| `Encodings/training.xml` | 34,310 | 34,487 | The Tutor's lesson and flashcard index (points at lesson RTF/TXT files, which are not XML and not included) | a flashcard set renamed "... - Ashkenazim" and a "Trope Chart (Sephardi tradition)" set added |
| `Help-TT6/uhindex.xml` | 3,239 | 3,239 | Help system keyword index (topic → help page) | identical |
| `Help-TT6/uhtoc.xml` | 3,350 | 3,346 | Help system table of contents | two help-page file names changed (`%20` → `_`) |

### TropeTrainer 5

8 files. TT5 has no Tehillim, so no `tropedef Tehillim.xml`.

| file | 5.0.356 bytes | what it is | vs 6.0.422 |
|---|---:|---|---|
| `Encodings/tropedef.xml` | 1,591,360 | Melody definitions for Torah, Haftarah, High Holidays, the blessings and Tehillim: 64 styles | see [Melody styles by release](#melody-styles-by-release); 6.0 also adds a blank line between most lines |
| `Encodings/tropedef Megillot.xml` | 434,223 | Melody definitions for the Megillot: 11 styles (capital M in the file name; the file starts with blank lines before `<?xml`) | same 11 styles; tradition names and one style's notes differ |
| `Encodings/tropenames3.xml` | 50,653 | Trope-mark names per naming tradition: 14 traditions | 6.0 adds the `YERUSHALMI` and `TAAMEI_EMET` traditions |
| `Encodings/sedrot.xml` | 194,544 | The reading catalogue: 86 `<READING>`s, 1,033 `<OPTION>`s | 6.0 has 95 readings and 1,295 options: it adds the Tehillim readings, a "Megillot" reading and eight "Demo - ..." readings, and spells `Va'etchanan` (TT5 `Va'Etchanan`); TT5 has "Tropes - Common Names", "Tropes - Academic Names", "Test" and one unnamed reading that 6.0 drops |
| `Encodings/custom sedrot.xml` | 36 | Empty custom-readings list | same content; LF line endings instead of CRLF |
| `Encodings/training.xml` | 28,230 | The Tutor's lesson and flashcard index: 5 `<TRAINING>`s | 6.0 adds a "Tehillim Tutorial" (6 trainings) |
| `TT5Help/uhindex.xml` | 3,274 | Help system keyword index: 54 topics | 6.0 has 52; TT5 help pages are named `...-TT5.html` |
| `TT5Help/uhtoc.xml` | 2,858 | Help system table of contents: 17 pages | 6.0 has 18; TT5 help-page names |

### TropeTrainer 2, 3 and 4

TT2 has no Megillot file and no custom-readings file; its Megillot styles are inside `tropedef.xml`. The
trope-name file is `tropenames.xml` before TT5 and `tropenames3.xml` from TT5 on.

| file | bytes |
|---|---:|
| `2.2.113-demo/Encodings/sedrot.xml` | 164,754 |
| `2.2.113-demo/Encodings/training.xml` | 19,828 |
| `2.2.113-demo/Encodings/tropedef.xml` | 622,292 |
| `2.2.113-demo/Encodings/tropenames.xml` | 26,360 |
| `3.2.166/Encodings/custom sedrot.xml` | 36 |
| `3.2.166/Encodings/sedrot.xml` | 173,668 |
| `3.2.166/Encodings/training.xml` | 27,904 |
| `3.2.166/Encodings/tropedef Megillot.xml` | 350,130 |
| `3.2.166/Encodings/tropedef.xml` | 1,037,925 |
| `3.2.166/Encodings/tropenames.xml` | 29,563 |
| `4.1.196/Encodings/custom sedrot.xml` | 36 |
| `4.1.196/Encodings/sedrot.xml` | 175,551 |
| `4.1.196/Encodings/training.xml` | 27,907 |
| `4.1.196/Encodings/tropedef Megillot.xml` | 350,130 |
| `4.1.196/Encodings/tropedef.xml` | 1,204,967 |
| `4.1.196/Encodings/tropenames.xml` | 32,870 |

### SHA-256

```
16c17005e3dab446830efeb4f6e415985890d2db056e0a7cc284d74d59382ea8  2.2.113-demo/Encodings/sedrot.xml
b3c3b1617cabad5d2a5f625e6b580ea0c4283fc197559c6347d9cabe22c4e853  2.2.113-demo/Encodings/training.xml
3b1fe4f04d77fe720df82816179429cc897827d029a260dc9ab784a61edadfc4  2.2.113-demo/Encodings/tropedef.xml
1976b440cb3dc04eca98d290ea3c636e0d73ad63f066a39132f69b3528d9df6c  2.2.113-demo/Encodings/tropenames.xml
fd90c5c7a75b006cf87312d7ccab79b99d3b85ecc3edc5927160c56e75731861  3.2.166/Encodings/custom sedrot.xml
465b500f10c3e4c464eb4c8af6427dd56f372c7c6c27facd410568c85ce24130  3.2.166/Encodings/sedrot.xml
2cf3ae13504ff9fd6fb3be57938279d0a38b55dd1792474a526dc2e39ea762c8  3.2.166/Encodings/training.xml
57e2aea32b03b622890849e3dfcdb5f60f8bd58d9ec7cce140aeb31c7a910869  3.2.166/Encodings/tropedef Megillot.xml
cea4e19aa5d99c61801f3244a79037152f7a6ef6a61fa1c104fa2ae5c8391ba0  3.2.166/Encodings/tropedef.xml
f818a1d521c338ff071f62984a1e49c823acc95f8dd28565f9b7690c251bc0e1  3.2.166/Encodings/tropenames.xml
fd90c5c7a75b006cf87312d7ccab79b99d3b85ecc3edc5927160c56e75731861  4.1.196/Encodings/custom sedrot.xml
101fcd6f6ba503ff5bf55d8c624414f42aa30c33d59b6796b48c57e7c30ed7fc  4.1.196/Encodings/sedrot.xml
d1949e342398b734cae908d4f5946d6ab917018612c1217133b8be0df55b9a74  4.1.196/Encodings/training.xml
e0f685cbbaeca1d1e3353be3c5bed916808e17630a83c99e330618db8a334c46  4.1.196/Encodings/tropedef Megillot.xml
6d752d28857faf16ea08268daa1c5da05073f52b95c3b5fbe3a16de91e29c43f  4.1.196/Encodings/tropedef.xml
4fb13fdf4a9e971692de0a03e0934da1d47d8e5a16d504e63bc3da2fe0cf4623  4.1.196/Encodings/tropenames.xml
fd90c5c7a75b006cf87312d7ccab79b99d3b85ecc3edc5927160c56e75731861  5.0.356/Encodings/custom sedrot.xml
6643c9b7a19c9acc0850942b4eeca0ce16199f8ccd96158a655c9f8273789fd2  5.0.356/Encodings/sedrot.xml
f816d9e7fb9ecf7cbc3fbe40ca8e24c5741850bdb4b00604607dc5216f106722  5.0.356/Encodings/training.xml
c174cec063cc8eff8e06fd05e8a56001842805d12bbfad179431553bf34b3ac9  5.0.356/Encodings/tropedef Megillot.xml
444fc0cfe3f2d0f95f9f0d9aeccb1f5cd88610bef0d536bcb08f6c7b361932d3  5.0.356/Encodings/tropedef.xml
6826fb3e0ffcfac5e2216ddcc2a9985929ad0a903283f2b77cf463287ce0175c  5.0.356/Encodings/tropenames3.xml
0ef50b6f71c72a15847ef588b2675a210fa74a19f75928cbb60b996b3350aac4  5.0.356/TT5Help/uhindex.xml
b7f05c5c7dd86cb17f6595ce361dc273056f789e230dcba027542ca365a175ae  5.0.356/TT5Help/uhtoc.xml
07514558580a9bf511fdc64fbb9d9a5c25c6fc9b58b77f457ed3775ea606ded4  6.0.422/Encodings/custom sedrot.xml
89d0b8197d62940b5bc8dcecda13dcb8e2a02b23631dbbce8b02279ba57fd56c  6.0.422/Encodings/sedrot.xml
ac63efd250837a4ba922eacd57760e85019ecd81e74083ebed4cbc8317f42805  6.0.422/Encodings/training.xml
96b7bad0432fca5c7fdd5921ed84925d0c69ed34fbdaf32dd38eb1fe1b959f20  6.0.422/Encodings/tropedef Tehillim.xml
a40a055062e76148370aa89aa019fef972ed6ea53f0a069dfda56a50913f8d2e  6.0.422/Encodings/tropedef megillot.xml
1952c2dd15c5dd93625022f78e6094027fe87c7b8e3b8a47b0bd71bcf3262c0b  6.0.422/Encodings/tropedef.xml
2add39227339e5dfc6ccc21aaffcd1609be7f00bfa2a56f1804f58b6a91e21ab  6.0.422/Encodings/tropenames3.xml
ead333a00ca0e368391dad178fdf833cbc10a3cabd177c16fd40706331a4dbad  6.0.422/Help-TT6/uhindex.xml
6302e347b420dc039b6b0cfe3b14b43d51423bdc82e3083c63f28e7d0b58e270  6.0.422/Help-TT6/uhtoc.xml
ad86c6ad40436a911d112d99cb58f7638c89f16972141470c9629130c18e575a  6.0.428/Encodings/custom sedrot.xml
e530af251b44df0d865c10113de904457205a3a4623def6ff5149a69b7c73420  6.0.428/Encodings/sedrot.xml
764540efe2e2cc5bdea8d844ceda6d939b9d8d2a80bcfc31c34e26afd1f926b6  6.0.428/Encodings/training.xml
96b7bad0432fca5c7fdd5921ed84925d0c69ed34fbdaf32dd38eb1fe1b959f20  6.0.428/Encodings/tropedef Tehillim.xml
d73f9d37f8d559edfe0bb7cb2b1f459c9bbff8dd83011e96d072f3e6eb337ed8  6.0.428/Encodings/tropedef megillot.xml
29e4a96e4d7870772e7711b6b176d25e154a977069d8043b9a8599a533861e2f  6.0.428/Encodings/tropedef.xml
2add39227339e5dfc6ccc21aaffcd1609be7f00bfa2a56f1804f58b6a91e21ab  6.0.428/Encodings/tropenames3.xml
ead333a00ca0e368391dad178fdf833cbc10a3cabd177c16fd40706331a4dbad  6.0.428/Help-TT6/uhindex.xml
61d1b1b4e8d021c83844db948602af1224289bae101e722949a780cd118c624d  6.0.428/Help-TT6/uhtoc.xml
```

## How the releases differ

The study above compares the melodies in depth (pp. 23–27). This section summarises the files.

### Melody styles by release

| release | `tropedef.xml` styles | Megillot styles |
|---|---:|---:|
| 2.2 | 32 (Megillot styles included) | — |
| 3.2 | 45 | 8 |
| 4.1 | 52 | 8 |
| 5.0 | 64 | 11 |
| 6.0.422 | 67 | 11 |
| 6.0.428 | 67 | 11 |

- **2.2 → 3.2:** 18 styles added, among them Common Melody (Torah and Haftarah), Rosowsky (High Silluq),
  Binder/Mod 1, Binder Mod 2, Avery/Binder, Hungarian, Goldenberg, Landau, Urstein and Moroccan - Casablanca.
  The Spiro Esther, Eichah and Ruth/Koheles/Shir Hashirim styles move to the new Megillot file; a
  "Spare" placeholder and "Sephardic - Moroccan" (Torah) are gone.
- **3.2 → 4.1:** Rosenbaum/Lipton (replacing "Rosowsky/Lipton"), Propis, Weisberg and Zemel are added
  (Torah and Haftarah each).
- **4.1 → 5.0:** 12 styles added (J.Jacobson, N.Schwartz, Shleifer, Avery/Binder - Mod 2, Binder/Avery Mod
  3, Jacobson High Holiday, N.Schwartz Haftarah and High Holy Days, Eliot Vogel, Spiro/Weber High Sof
  Pasuk, Schubert Torah and Haftarah), and three Megillot styles (Rosen/JTS Eichah, Esther Binder - JTS
  with Jacobson extras, Rosowsky/JTS).
- **5.0 → 6.0.422:** TropeTrainer 6 adds Tehillim (a separate `tropedef Tehillim.xml`, the Tehillim
  readings and tutorial), four melody styles and two trope-name traditions. Compared with 6.0.422,
  ignoring indentation and blank lines (the 6.0 `tropedef.xml` has a blank line between most lines):

  - **The same in both, note for note:** 40 of the 64 `tropedef.xml` styles and 3 of the 11 Megillot styles.
  - **Only the trope-name tradition differs:** 10 `tropedef.xml` styles and 7 Megillot styles. TT5 gives
    them the generic `ENCODING="ASHKENAZ"`, and 6.0 a specific tradition (`ASHKENAZ-BINDER`, `-SPIRO`,
    `-COMMON NAMES` or `-ACADEMIC NAMES`). These are Chabad (Torah, Haftarah, High Holiday, Esther), Spiro
    (Torah blessings, High Holiday, Esther, Esther no detours, Eichah, Eichah no detours, Ruth / Koheles /
    Shir Hashirim), Grob (Torah, Haftarah), British (Torah, Haftarah), Binder (Torah blessings) and
    Rosen/JTS (Eichah).
  - **Notes differ:** 12 `tropedef.xml` styles and 1 Megillot style, nearly all by one to three notes:

    | style | used for | difference in 6.0.422 |
    |---|---|---|
    | Binder, Binder/Mod 1, N.Schwartz | Torah | in one context a repeated upbeat note is dropped and the next note becomes the upbeat |
    | Binder Mod 2 | Torah | in the same context, one more note is marked as an upbeat |
    | Avery/Binder, Avery/Binder High Sof Pasuk, Avery/Binder - Mod 2 | Torah | the same upbeat change as Binder, and one upbeat pitch D → a |
    | Binder Hi Holiday (Mod), Binder High Holiday | High Holiday Torah | a repeated upbeat note dropped (in Binder High Holiday the next note becomes the upbeat); tradition `ASHKENAZ-BINDER` |
    | Jacobson High Holiday | High Holiday Torah | two notes swap which one is the upbeat; new attribute `TRUNCATE_EXTRA_UPBEATS="TRUE"` |
    | Eliot Vogel | Haftarah | two repeated upbeat notes dropped |
    | Binder | Haftarah blessings | much larger in 6.0 (1,260 → 1,619 lines: 361 lines added, 2 removed); tradition `ASHKENAZ-BINDER` |
    | Rosowsky/JTS | Ruth / Koheles / Shir Hashirim | four note lines changed; new attribute `PREFER_FLATS="FALSE"`; tradition `ASHKENAZ-ACADEMIC NAMES` |

  - **Only in TT5:** `Ashkenazic - Shleifer (Reform Standard)` (Haftarah blessings, G MINOR), which 6.0
    renames `Ashkenazic - Schleifer` and extends (1,255 → 1,606 lines); and `Sephardic - Moses
    Gaster(Spanish-Portuguese)` for **Tehillim** (C MAJOR, "The standard melody of Spanish-Portuguese
    synagogues."), which 6.0 replaces with its separate `tropedef Tehillim.xml` (style `Sephardic - Syrian`).
  - **New in 6.0.422:** `Ashkenazic - Wolff/Portnoy` (Torah), `Ashkenazic - King` (Torah and Haftarah) and
    `Sephardic - Yerushalmi` (Torah).
- **6.0.422 → 6.0.428:** a small data update with the same files and styles. Two of the 79 styles change:
  one pitch setting in Sephardic - Moroccan - Casablanca (`PITCHBEND` 4 → 0, the old value kept as
  `xPITCHBEND`), and the Esther "Binder - JTS with Jacobson extras" style (164 `<CONTEXT>` note blocks
  added, 113 → 277, and two Esther 11 `<MELODY>` entries changed). The other file differences are in the
  last column of the TropeTrainer 6 file table.

Styles that keep their name usually change some notes from one major version to the next.

## The original sources

**The product.** TropeTrainer is a Hebrew cantillation trainer for Windows and Mac by Kinnor Software,
Inc. It shows the Torah, Haftarah, Megillot and Psalms text with trope marks and chants it in a chosen
melody tradition through a built-in DECtalk voice. Versions 5 and 6 are REALbasic/Xojo programs. Kinnor
Software has gone out of business and kinnor.com no longer serves the downloads. TropeTrainer 6 was sold
in tiers (Standard, Deluxe, and add-ons such as Tehillim).

Nothing from the version 2–5 installers was run. They were read with small read-only Python scripts,
`unshield` 1.5.1 and `cabextract` 1.11, and each program's version comes from its own version resource.

### 2.2, 3.2 and 4.1

| release | program version | source | what it is |
|---|---|---|---|
| 2.2 demo | 2.2.0.113 | Wayback Machine copy of `http://www.kinnor.com/Demo/TTDemoV220a.exe` (captured 2002-10-16): 2,509,897 bytes, sha256 `fab370c9619a499135bc6885825ed9bd8d54ecf4b4fa319d7cb5dbf58902c991` | The free demo (ReadMe dated March 24, 2002). Kinnor's download page called the demo "a fully functional version of the TropeTrainer software, except it only includes text from the first three verses of the Bereishit", so the melody and calendar files are the full ones. An InstallShield 3 package: the files are PKWARE-DCL-compressed inside it and were decompressed with a Python port of the public "blast" algorithm (checked against its reference test vector, and the decompressed `dtalk_us.dic` is byte-identical to the one in 3.2). No full TT2 release was found. |
| 3.2 | 3.2.0.166 | Internet Archive <https://archive.org/details/Trope_Trainer_Kinnor_Software_Inc._Version_3.2_2005>, the CD image (13,049,856 bytes, md5 `02a63b95de4acf3779864d4017762d28`, matching the item; sha256 `17d86de5480df438acf434b8cb6a95c804040668ada502a1a59f1fd1cf5cb100`) | The 2005 retail CD. A Windows Installer (MSI) package; the files are in `Data1.cab` under short key names (`custom_sedrot.xml`, `tropedef_megillot.xml`), and are stored here under the names the MSI installs them as (`custom sedrot.xml`, `tropedef Megillot.xml`). Contents unchanged. |
| 4.1 | 4.1.0.196 | Wayback Machine copy of `http://www.kinnor.com/TT/TT4_196.exe` (captured 2007-03-29): 7,176,528 bytes, sha256 `ed581214cf6719135ee9634e6dc5d17c990f62f22bef4fc90bba2c341be50b24` | Kinnor's downloadable TT4 installer (ReadMe dated February 28, 2007). An InstallShield 10.5 web package; its `data1.hdr`/`data*.cab` are stored uncompressed inside the .exe and were carved out, then unpacked with `unshield`. |

### 5.0.356: retail CD-ROM

- **Internet Archive item:** <https://archive.org/details/tropetrainer-5.0.356-cdrom>, file
  `tropetrainer-5.0-r356.iso`. The retail pressed CD-ROM of TropeTrainer 5.0, Release .356, for Mac OS X
  10.4+ and Windows XP/Vista/7 (disc and packaging © 2011, installer files dated December 2012). Volume
  label `TropeTrainer5`. It holds an InstallShield Windows installer (`setup.exe` with `data1.hdr`,
  `data1.cab`, `data2.cab`), the Mac installer `TTMacSetup.0356.dmg`, and two PDF guides. The Windows
  program in it, `TropeTrainer5.exe`, reports version **5.0.356.0**.
- **Disc image:** 59,748,352 bytes, md5 `528711caaea79d7130efbb8cfb8b8bfd`, sha256
  `b3a9d08423f708a69a43c60cf646a7decf125b7dcb15f4962151bc756add4595` (both match the item's own checksums).
- **Installer cabinets:** `data1.hdr` 37,246 bytes, sha256
  `109143b1c956da02909d139a12814a12896b8cd19091a3da2f1b6e8a3742155a`; `data1.cab` 734,420 bytes, sha256
  `18b46aee9220a35e6d6f70e1f2c639ef2dd7e67c83276dfe65e062f9b096d569`; `data2.cab` 18,455,254 bytes,
  sha256 `32f065945cb9f3bd0d8fecf78b5f8c7d7f299fabdf7b09eef0d0036e06d45c6c`.
- **How the files were taken:** the installer was not run. The files were read out of the ISO image and
  then out of the InstallShield cabinets with `unshield` 1.5.1 (184 files in all, 8 of them XML). The
  `Encodings` component holds the six `Encodings/` files (plus `phonemes.ini`, which is not XML and is not
  here); the help component holds `uhindex.xml` and `uhtoc.xml`. The Mac `.dmg` was not opened.

### 6.0.422: retail Standard CD

- **Internet Archive item:** <https://archive.org/details/tropetrainer-6.0-standard-r423-cdr>.
  A preserved TropeTrainer 6.0 Standard CD-R (a Toast HFS+/ISO 9660 hybrid). It holds the Windows
  installer `TropeTrainerWinSetup.422.exe` and the Mac installer `TTMacSetup.0422.dmg`, both dated
  2017-12-11. The item name says "r423", but the Windows program it installs reports version
  **6.0.422.1**.
- **Disc image:** 82,913,280 bytes, md5 `a7e7b8222f8fb260f94195abe88396a1`, sha256
  `8cd841386474037ed07661c2161ab8d9412fb8e2a7b1d5b73df079e1eccc4296`.
- **Installer:** `TropeTrainerWinSetup.422.exe`, 56,113,304 bytes, md5 `924cb404bdd4542ff779668ee731b4e3`,
  sha256 `4a2dabc25e588293e1e2423a4f55a90e0246ba9e479e5d6cd88f3bf6286a4bd4`.
- **How the files were taken:** the Windows installer was run under Wine, and the files were copied from
  the folders it created: `C:\ProgramData\Kinnor Software\Trope Trainer\Encodings\` and
  `C:\Program Files\Kinnor Software\TropeTrainer6\Help-TT6\`. They still carry the installer's
  2016–2017 timestamps, so the program had not changed them.

### 6.0.428: Deluxe program folder (zip)

- **Internet Archive item:** <https://archive.org/details/trope-trainer-6>, file `TropeTrainer6.zip`
  (107,822,672 bytes, md5 `3c75a296c0e010eb2b26de1c289ebdc8`, sha256
  `2b4c6d0b019aaaf21e1ce9a04cf188a2981d20a5419de87af4c8068b5f9fbfdf`).
  This is not an installer. It is a copy of an already-installed Deluxe edition, with folders named
  `copy content to C Program Files 86/TropeTrainer6/` and
  `copy content to C ProgramData/Kinnor Software/`, plus a `Fonts and Registy/` folder. Its program
  reports version **6.0.428.1**, a later build than the retail CD.
- **How the files were taken:** extracted straight from the zip, from
  `copy content to C ProgramData/Kinnor Software/Trope Trainer/Encodings/` and
  `copy content to C Program Files 86/TropeTrainer6/Help-TT6/`. They are byte-identical to the zip
  entries.

## Other copies found, not added

Further builds of the same major versions, all Wayback Machine copies of kinnor.com downloads. Any of
them can be added.

| file | program version | bytes | sha256 |
|---|---|---:|---|
| `Demo/TTDemoV300.exe` | 3.0.0.129 demo | 2,690,507 | `9f412c112ae75851f9d1edca9aed96fb97807b3a9339a1ca8859431e1d6ab974` |
| `Demo/TTDemoV310.exe` | 3.1.0.152 demo | 2,775,381 | `06618ffe6b3660b890de64f9ab1cea22f2529f57513a2c7fe0ba86327c361d0a` |
| `Demo/TTDemoV320.exe` | 3.2 demo | 3,468,042 | `8250b601941d500f7797a16dd8a54f629b5f641fdc1e246759fcad98b7b4e392` |
| `updates/TTU330_177.exe` | 3.3 update | 5,629,416 | `0e173c4da37fdfa3cdb8b2a2ed4f14a0b6fa33e35405305d95cb3825d2ba1aea` |
| `updates/TTU340_178.exe` | 3.4.0.178 update | 5,636,041 | `0487c72da0f10ef9adbca3146020ad4fc3d3dc9a6aa9f41da47c25cb81611249` |
| `TT/TT4_191.exe` | 4.1.0.191 | 7,554,592 | `4b51617960b016de803f45e3f1ddbb4c15cd94a90419104bdd5f9a1d99d7668c` |
| `TT/TT4_195.exe` | 4.1.0.195 | 7,535,510 | `fd2973b24dc3722f4a6c5cccad2edba1d20c4886fe3f8bc05c364f75cb50be89` |
| `updates\TTU230_120_All.exe` | 2.3 update | 3,092,696 | `2c3bf555dd45be51b723675e63567baf7a08fd4b37aff2be8472146c82d01782` |

The 2.3 update is Kinnor's own updater program, not an InstallShield package, and its payload is in a
format that could not be read without running or reverse-engineering it, so its files (which include
per-melody `encodings\tropedef 01Rosowsky.xml` … `07Gaster.xml`) are not extracted.

The 2.3 update is Kinnor's own updater program, not an InstallShield package, and its payload is in a
format that could not be read without running or reverse-engineering it, so its files (which include
per-melody `encodings\tropedef 01Rosowsky.xml` … `07Gaster.xml`) are not extracted.

## Not found

- **TropeTrainer 1.x.** Not on the Internet Archive (searches for `tropetrainer`, `"trope trainer"`,
  `kinnor` and title words). The Wayback Machine's kinnor.com captures start in 2001, when the store page
  already sold version 2.1.0, and none of the captured kinnor.com URLs is a 1.x download.
- **TropeTrainer 4.1.208**, the "Version 4 final update" that kinnor.com's downloads page linked as
  `TT/TT4_208a.exe` (page captured 2015-01-06). The Wayback Machine has no capture of that file, while it
  does have TT4_191, TT4_195 and TT4_196 from the same folder.
- **Any TropeTrainer 5.1 build.** Kinnor's download pages linked `TT/TropeTrainerWinSetup.NNN.exe` and
  `TT/TTMacSetup.0NNN.dmg` for builds from 5.0.335 to 5.1.380 (5.1.377 in the capture of 2016-01-20). The
  Wayback Machine has none of these files: a listing of everything it holds under `kinnor.com/TT/`
  returns TT4_191, TT4_195 and TT4_196 but no `TropeTrainerWinSetup` or `TTMacSetup` file apart from two
  7 KB error pages for 6.0.428. The Internet Archive has no 5.1 item. Download-listing sites (Software
  Informer, Mac Informer, Free Download Manager) list 4.1.208 or 5.0.360 at most and link back to
  kinnor.com rather than hosting a file. kinnor.com itself is now a parked domain.
- **TropeTrainer 7 or later.** No such version: 6 was the last release before Kinnor Software closed.
  (TropeTrainer Mobile for iOS and the newer web-based TropeTrainer at tropetrainer.com are separate
  products and are not covered here.)
