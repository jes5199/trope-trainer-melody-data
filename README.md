# TropeTrainer 6 melody data

The cantillation (trope) melody definitions shipped with **TropeTrainer 6** (Kinnor Software, defunct),
extracted verbatim from the original program's data folder. Nothing else from the program is here: no
code, no binaries, no reading text, and no keys or serials.

The files are plain XML exactly as the program ships them (CRLF line endings preserved; `.gitattributes`
stops git from converting them). They are not edited, reformatted or decoded.

## Files

| file | bytes | what it is |
|---|---:|---|
| `6.0.422/tropedef.xml` | 1,779,506 | Torah and Haftarah melodies: 67 `<TROPEDEF>` styles (32 Torah, 25 Haftarah, 6 High Holiday, 2 Torah-blessing, 2 Haftarah-blessing) |
| `6.0.422/tropedef megillot.xml` | 434,294 | Megillot melodies: 11 styles (6 Esther, 3 Eichah, 2 Ruth/Koheles/Shir Hashirim) |
| `6.0.422/tropedef Tehillim.xml` | 19,861 | Psalms melody: 1 style (Sephardic - Syrian) |
| `6.0.428/tropedef.xml` | 1,779,521 | Torah and Haftarah, build 6.0.428: the same 67 styles; one line differs from 6.0.422 (Sephardic - Moroccan - Casablanca: `PITCHBEND` 4 becomes 0, the old value kept as `xPITCHBEND`) |
| `6.0.428/tropedef megillot.xml` | 476,943 | Megillot, build 6.0.428: the same 11 styles; adds 164 `<CONTEXT>` note blocks and changes two Esther `<MELODY>` entries compared with 6.0.422 |
| `6.0.428/tropedef Tehillim.xml` | 19,861 | Psalms, build 6.0.428: byte-identical to the 6.0.422 file |

SHA-256:

```
1952c2dd15c5dd93625022f78e6094027fe87c7b8e3b8a47b0bd71bcf3262c0b  6.0.422/tropedef.xml
a40a055062e76148370aa89aa019fef972ed6ea53f0a069dfda56a50913f8d2e  6.0.422/tropedef megillot.xml
96b7bad0432fca5c7fdd5921ed84925d0c69ed34fbdaf32dd38eb1fe1b959f20  6.0.422/tropedef Tehillim.xml
29e4a96e4d7870772e7711b6b176d25e154a977069d8043b9a8599a533861e2f  6.0.428/tropedef.xml
d73f9d37f8d559edfe0bb7cb2b1f459c9bbff8dd83011e96d072f3e6eb337ed8  6.0.428/tropedef megillot.xml
96b7bad0432fca5c7fdd5921ed84925d0c69ed34fbdaf32dd38eb1fe1b959f20  6.0.428/tropedef Tehillim.xml
```

Each `<TROPEDEF>` is one melody style. Its attributes give the name shown in the program's melody list,
the reading type it applies to, the naming tradition for the trope marks (`ENCODING`), the key, pitch
settings and a short description. Inside are lesson notes (prose shown in the tutor) and, for each trope
mark, the notes and durations sung on it. The melody names are the same in both builds; the list is
below.

## Where the files came from

The program keeps these files in `C:\ProgramData\Kinnor Software\Trope Trainer\Encodings\`. They are
read as plain XML: no decryption or decoding was needed, and the bytes here are the bytes on disk.

- **6.0.422** (the retail Standard release): installed from the TropeTrainer 6.0 Standard CD image
  preserved on the Internet Archive (`tropetrainer-6.0-standard-r423-cdr`; ISO md5
  `a7e7b8222f8fb260f94195abe88396a1`). It was installed under Wine and the files were copied from the `Encodings` folder
  the installer created.
- **6.0.428** (the later Deluxe build): taken from the Internet Archive item `trope-trainer-6`, file
  `deluxe-TropeTrainer6.zip` (md5 `3c75a296c0e010eb2b26de1c289ebdc8`), at
  `copy content to C ProgramData/Kinnor Software/Trope Trainer/Encodings/` inside the zip.

## Melody styles

`tropedef.xml` (Torah / Haftarah / High Holiday / blessings):
Ashkenazic: Common Melody (Torah, Haftarah); J.Jacobson; N.Schwartz (Torah, Haftarah, High Holy Days
high key); Rosowsky (Torah, High Silluq, Haftarah); Rosenbaum/Lipton (Torah, Haftarah); Propis (Torah,
Haftarah); Weisberg (Torah, Haftarah); Schleifer (Haftarah blessing); Binder (Torah, Haftarah, Torah
blessing, Haftarah blessing, High Holiday, Hi Holiday (Mod), Mod 1, Mod 2); Wolff/Portnoy; Avery/Binder
(Torah, High Sof Pasuk, Mod 2); Binder/Avery (Reform Standard, Mod 2, Mod 3: Haftarah); Jacobson High
Holiday; Chabad (Torah, Haftarah, High Holiday); Spiro (Torah, Haftarah, Torah blessing, High Holiday);
Spiro/Weber High Sof Pasuk (Haftarah); Grob (Torah, Haftarah); Kreinces (Torah, Haftarah); Eliot Vogel
(Haftarah); British (Torah, Haftarah); Hungarian (Torah, Mod 1); Urstein (Haftarah); Goldenberg (Torah,
Haftarah); Landau (Torah); Zemel (Torah, Haftarah); Schubert (Torah, Haftarah); King (Torah, Haftarah).
Sephardic: Yerushalmi (Torah); Moroccan - Casablanca (Torah); Moroccan - (Idelsohn) (Torah); Moroccan
(Haftarah); Syrian - Halab (Aleppo) (Torah, Haftarah); Moses Gaster (Spanish-Portuguese) (Torah,
Haftarah).

`tropedef megillot.xml`: Esther: Binder: No detours; Jacobson; Chabad; Spiro; Spiro: No Detours;
Esther Binder - JTS with Jacobson extras. Eichah: Spiro; Spiro: No detours; Rosen/JTS. Ruth / Koheles /
Shir Hashirim: Spiro; Rosowsky/JTS.

`tropedef Tehillim.xml`: Sephardic - Syrian.

## Left out, and why

These are in the same data folder, or ship with the program, but are not melody data:

- `tropenames3.xml`: trope mark names in each naming tradition (labels, not melodies).
- `sedrot.xml`, `custom sedrot.xml`: the reading calendar and the verse ranges of each reading.
- `training.xml`: the tutor's lesson index (it points at lesson text files).
- `US004.ttt`: the Bible text with trope marks (encrypted; text, not melody).
- `TfTr.db`: the prayer database from the Deluxe edition, belonging to Kinnor's Tefillah Trainer
  product. It holds sung note streams for prayers, but TropeTrainer 6 never opens it, it is encrypted,
  and it is prayer content rather than trope melody, so it is excluded.
- `Wav/Intro.mas`: an audio intro clip.
- The program itself, its libraries, help files and the DECtalk speech engine (code and binaries).
