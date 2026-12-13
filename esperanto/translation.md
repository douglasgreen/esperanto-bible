# Esperanto Bible Translation

## Purpose

Translate English biblical text to Esperanto with 100% consistency for proper names, place names,
and the divine name, following a strict one-sound-one-letter principle.

## When to Use

- Translating any verse/pericope/book EN -> EO
- Normalizing drafts or building `glossary.json`
- QA for `Jave`, `s/z`, `-ujo/-io`, and accusative handling

## Workflow

### 1. Classify

`PERSON_MALE` / `PERSON_FEMALE` / `PLACE` / `PEOPLE_GROUP` / `DIVINE_NAME`. Look up Hebrew/Greek
IPA.

### 2. Personal Names

**2.1 Vowel endings preserved:** If source ends in `-a, -i, -e, -u` and name is not routinely made
into adjective/verb, keep it. Do NOT force `-o`: `Juda` (the person), `Elija`, `Levi`, `Joŝua`

**2.2 Consonant endings gendered:** Only consonant-final names add a vowel:

- male `+o`: `Johano`, `Davido`, `Simono`, `Arono`
- female `+a`: `Elizabeta`, `Tamara` (from `Tamar` + `-a`)

**2.3 Do not cross-correct:** Male `*Jonao` from `Jona` is forbidden; female `*Jo-o` from `Jo` is
forbidden. Keep original vowel even if cross-gender.

**2.4 Accusative `-n` on any vowel:** Add `-n` directly: `Jave` -> `Javen`, `Elizabeta` ->
`Elizabetan`, `Maria` -> `Marian`, `Johano` -> `Johanon`

### 3. Yahweh

Always `Jave`, never `Jehova` / `la Eternulo Dio`. `Jehova` is the hybrid reading `Yᵉhôvâh` with
points of `a.do.na`.

- Nominative: `Jave`
- Accusative: `Javen`

```text
EN: Yahweh said to Moses
EO: Jave diris al Moseo
WRONG: Jehova diris al Moseo / La Eternulo diris al Moseo
```

### 4. Place Names

| Base Type                      | Suffix                     | Example                                      |
| ------------------------------ | -------------------------- | -------------------------------------------- |
| Root is ethnonym not toponym   | `-ujo` container of people | `judo` -> `Judujo`, `hispano` -> `Hispanujo` |
| Root is toponym in Latin `-ia` | `-io`                      | `Egiptio`, `Babilonio`, `Asirio`             |
| Simple consonant-final toponym | `+o`                       | `Sinajo`, `Karmelo`                          |
| Compound `Bet-, Be'er-`        | First element no `-o`      | `Bet-Leĥem` also attested as `Bet-Lehxem`    |

**4.1** Final `-s` dropped: `Moses` -> `Moseo`, `Jesus` -> `Jesuo` (Greek nominative `-s`). **4.2**
`Egiptio` -> adjective `egipta` (lowercase, drop `-i-`). Same for `Babilonio` -> `babilona`.

### 5. Capitalization

- Proper name: Capitalized: `Egiptio`, `Judo` (person)
- Proper adjective: lowercase: `egipta`, `juda`, `babilona`, `hebrea`

### 6. Transliteration

`s` = /s/, `z` = /z/, `ŝ` = /ʃ/, `ĵ` = /ʒ/, `c` = /t͡s/, `ĥ` = /x/.

Never use `s` for /z/. Use `z` strictly for /z/.

## Example Names

Consolidated glossary, sorted alphabetically and grouped by base name.

| Esperanto       | English                   | Notes                                                                                                  |
| --------------- | ------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Abrahamo`      | Abraham                   | consonant `m` + `-o` male (2.2)                                                                        |
| `Abramo`        | Abram                     | consonant `m` + `-o`                                                                                   |
| `Aĥabo`         | Ahab                      | `ĥ` = /x/ (Hebrew ḥet), `b` + `-o`                                                                     |
| `Arono`         | Aaron                     | `n` + `-o`                                                                                             |
| `Asirio`        | Assyria                   | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Baalo`         | Baal                      | `l` + `-o`, long `a` kept                                                                              |
| `Babelo`        | Babel (Hebrew city)       | `l` + `-o` simple toponym (rule 4)                                                                     |
| `babilona`      | Babylonian                | adj lowercase: `Babilonio` -> `babilona` (4.2)                                                         |
| `Babilonio`     | Babylonia (empire/region) | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Babilono`      | Babylon (capital city)    | `n` + `-o` simple toponym (rule 4)                                                                     |
| `Baruĥo`        | Baruch                    | ĥ = /x/ (Hebrew ḥet), consonant + -o (2.2)                                                             |
| `Belŝazaro`     | Belshazzar                | ŝ = /ʃ/, r + -o (2.2); preface has "Belo" which is the common noun for "war" — not a valid proper name |
| `Benjameno`     | Benjamin                  | `n` + `-o`                                                                                             |
| `Bet`           | Beth; house               | first element of compound, no `-o` (rule 4): `Bet-Leĥem`                                               |
| `bet-leĥema`    | Bethlehemite (adj)        | proper adjective lowercase (rule 5)                                                                    |
| `Bet-Leĥem`     | Bethlehem                 | compound: `Bet` without `-o`, `ĥ` = /x/; also attested as `Bet-Lehxem`                                 |
| `Cebaoto`       | Sabaoth; of Armies        | `t` + `-o` (2.2)                                                                                       |
| `Ciono`         | Zion                      | `c` = /t͡s/ for Hebrew ṣadi                                                                             |
| `Danielo`       | Daniel                    | `l` + `-o`                                                                                             |
| `Davido`        | David                     | `d` + `-o`                                                                                             |
| `Edomo`         | Edom                      | `m` + `-o`                                                                                             |
| `Efraimo`       | Ephraim                   | `m` + `-o`                                                                                             |
| `egipta`        | Egyptian                  | adj lowercase: `Egiptio` -> `egipta` (4.2)                                                             |
| `Egiptio`       | Egypt                     | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Eleazaro`      | Eleazar                   | `r` + `-o`                                                                                             |
| `Elija`         | Elijah                    | vowel `-a` kept, do not force `-o` (2.1)                                                               |
| `Estera`        | Esther                    | consonant `r` female + `-a` (2.2)                                                                      |
| `Ezra`          | Ezra                      | vowel -a kept (2.1), not `*Ezdru` or `*Ezdro`; cf. Jehuda, Jeremia                                     |
| `Fariseo`       | Pharisee                  | /s/ -> `s` (rule 6)                                                                                    |
| `Filiŝto`       | Philistine                | `ŝ` = /ʃ/, `Filiŝtoj` pl.                                                                              |
| `Finicio`       | Phoenicia                 | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Galileo`       | Galilee                   | already ends in `-o`, not `*Galileio`                                                                  |
| `Gileado`       | Gilead                    | `d` + `-o`                                                                                             |
| `Ĥaldeano`      | Chaldean                  | noun `Ĥalde-ano` person; `ĥ` = /x/                                                                     |
| `Ĥaldeo`        | Chaldee                   | synonym, ethnonym; `ĥ` = /x/                                                                           |
| `Hamano`        | Haman                     | `n` + `-o`                                                                                             |
| `hebrea`        | Hebrew (adj)              | proper adjective lowercase (rule 5)                                                                    |
| `Hebreo`        | Hebrew (noun)             | capitalized ethnonym (rule 5, cf. `Judo`)                                                              |
| `Hispanujo`     | Spain (land of Hispanics) | `-ujo`: base `hispano` = person not place (rule 4)                                                     |
| `Isaako`        | Isaac                     | `k` + `-o`                                                                                             |
| `Israelo`       | Israel                    | `l` + `-o`                                                                                             |
| `Jakobo`        | Jacob                     | `b` + `-o`                                                                                             |
| `Jave`          | Yahweh                    | always `Jave`, never `Jehova` / `la Eternulo Dio` (rule 3); acc. `Javen`                               |
| `Jehoŝafato`    | Jehoshaphat               | `ŝ` = /ʃ/, `t` + `-o`                                                                                  |
| `Jehuda`        | Judah (person/tribe)      | keep `-a` (2.1); cf. `Judo` Jew, `juda` adj                                                            |
| `Jeremia`       | Jeremiah                  | vowel `-a` kept (2.1)                                                                                  |
| `Jeroboamo`     | Jeroboam                  | `m` + `-o`                                                                                             |
| `Jerusalemo`    | Jerusalem                 | `m` + `-o`                                                                                             |
| `Jesaja`        | Isaiah                    | vowel `-a` male kept (2.1)                                                                             |
| `Jesuo`         | Jesus                     | drop final `-s` (4.1); acc. `Jesuon`                                                                   |
| `Joabo`         | Joab                      | `b` + `-o`                                                                                             |
| `Johano`        | John                      | Greek nominative final -s dropped (cf. 4.1), n + -o (2.2)                                              |
| `Jonatano`      | Jonathan                  | `n` + `-o`                                                                                             |
| `Jordano`       | Jordan (river & region)   | `n` + `-o`; disambiguate by `rivero Jordano`                                                           |
| `Joŝua`         | Joshua                    | vowel `-a` male kept (2.1), `ŝ` = /ʃ/                                                                  |
| `Jozefo`        | Joseph                    | `f` + `-o`                                                                                             |
| `juda`          | Jewish                    | adj lowercase: `Judo` -> `juda` (rule 5)                                                               |
| `Judita`        | Judith                    | vowel -a female kept (2.1)                                                                             |
| `Judo`          | Jew                       | capitalized ethnonym (rule 5)                                                                          |
| `Judujo`        | Judea                     | `-ujo`: base `judo` = people not place (rule 4); cf. Luko 1:5                                          |
| `Kanaano`       | Canaan                    | `n` + `-o`                                                                                             |
| `Kapernaumo`    | Capernaum                 | `m` + `-o`                                                                                             |
| `Levido`        | Levite                    | `Levi` + `-ido` descendant                                                                             |
| `Manase`        | Manasseh                  | vowel -e kept (2.1), not *Manaseo; preface has "Manaseo" which wrongly forces -o                       |
| `Maria`         | Mary                      | vowel `-a` female                                                                                      |
| `Mateo`         | Matthew                   | consonant t + -o (2.2)                                                                                 |
| `Miriama`       | Miriam                    | consonant `m` female + `-a` (2.2, cf. `Tamara`); acc. `Miriaman`                                       |
| `Moabo`         | Moab                      | `b` + `-o`                                                                                             |
| `Moseo`         | Moses                     | drop final `-s` (4.1)                                                                                  |
| `Naamano`       | Naaman                    | `n` + `-o` (2.2)                                                                                       |
| `Nazareto`      | Nazareth                  | `t` + `-o`                                                                                             |
| `Nebukadnecaro` | Nebuchadnezzar            | `r` + `-o`; `c` = /t͡s/                                                                                 |
| `Noa`           | Noah                      | vowel `-a` male kept (2.1), not `*Noao` (2.3)                                                          |
| `Pereco`        | Perez (Peretz)            | `c` = /t͡s/ for Hebrew ṣ (rule 6)                                                                       |
| `Rebeka`        | Rebecca                   | vowel `-a` female kept (2.1)                                                                           |
| `Ruta`          | Ruth                      | consonant `t` female + `-a` (2.2, cf. `Tamara`)                                                        |
| `Salomono`      | Solomon                   | consonant m + -o (2.2)                                                                                 |
| `Samario`       | Samaria                   | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Samuelo`       | Samuel                    | `l` + `-o`                                                                                             |
| `Saŭlo`         | Saul                      | `ŭ` = /w/, `l` + `-o`                                                                                  |
| `Simono`        | Simon                     | `n` + `-o`                                                                                             |
| `Sinajo`        | Sinai                     | simple toponym + `-o` (rule 4 example)                                                                 |
| `Sirio`         | Syria                     | Latin `-ia` -> `-io`; `s` = /s/                                                                        |
| `Susana`        | Susanna; Susan            | vowel -a female kept (2.1)                                                                             |
| `Tamara`        | Tamar                     | consonant `r` female + `-a` (2.2)                                                                      |
| `Tobito`        | Tobit                     | consonant t + -o (2.2)                                                                                 |
