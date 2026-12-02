# Canonical pronunciation respelling scheme

This document defines the canonical IPA-to-pronunciation-respelling scheme used by this project.

The scheme is English-facing and project-owned. The Wikipedia pronunciation respelling key and Dictionary.com's IPA key informed its development, but neither external key is normative. The converter emits one canonical respelling for each accepted input; alternative spellings retained in mapping metadata are not emitted.

The executable contract lives in [`scheme-conformance.test.ts`](../src/scripts/scheme-conformance.test.ts). Changes to the rules in this document should normally be accompanied by matching conformance cases.

## Core output rules

Each accepted IPA phoneme or supported phoneme chunk has a canonical default respelling. Common English consonants usually keep their familiar letter, while vowels, affricates, and other ambiguous sounds use explicit spellings. The PRICE vowel `/aɪ/` additionally uses context-sensitive surface spellings, because concatenating `eye` with consonants makes familiar pronunciations difficult to read.

Primary stress (`ˈ`) uppercases the following syllable. For example, `ˈstrɪkt` becomes `STRIHKT`.

Secondary stress (`ˌ`) ends any pending primary-stress capitalization but has no visible marker of its own. For example, `ˈæbˌstrækt` becomes `ABstrakt`.

An explicit syllable boundary (period or space) normally becomes a space: `kæt.ər.pɪl.ər → kat er pihl er`.
Neither separator produces a space immediately before a [syllabic consonant](#syllabic-and-non-syllabic-marks). A period, but not a space, also disappears in the [PRICE sequence `aɪ.ɚ`](#diphthongs-and-vowel-sequences).
Inferred syllable boundaries affect stress but do not insert spaces.

Literal IPA wrappers `/`, `[`, and `]` are preserved.

Optional segments inside parentheses stay optional and are respelled normally. For example, `/səˈl(j)uːʃən/` becomes `/suhL(Y)OOshuhn/`. Parentheses that wrap the entire input are treated as input wrappers rather than as an optional group.

## Vowels

The scheme intentionally favors readable, stable spellings over preserving every narrow phonetic distinction.

| IPA                  | Canonical respelling | Notes                             |
| -------------------- | -------------------- | --------------------------------- |
| `æ`                  | `a`                  | TRAP-like vowel                   |
| `ɑ`, `ɑː`, `a`       | `ah`                 | Open vowel family                 |
| `ɔ`, `ɔː`, `o`, `oː` | `aw`                 | THOUGHT-like family               |
| `e`, `ɛ`             | `eh`                 | DRESS-like family                 |
| `i`, `iː`            | `ee`                 | FLEECE-like family                |
| `ɪ`                  | `ih`                 | KIT-like vowel                    |
| `ɒ`                  | `o`                  | LOT-like vowel                    |
| `u`, `uː`            | `oo`                 | GOOSE-like family                 |
| `ʊ`                  | `uu`                 | FOOT-like vowel                   |
| `ʌ`                  | `uh`                 | STRUT-like vowel                  |
| `ə`, `ɘ`, `ɜ`, `ɐ`   | `uh`                 | Reduced/central vowel family      |
| `ɚ`                  | `er`                 | Rhotic schwa                      |
| `ɝ`                  | `ur`                 | Stressed rhotic central vowel     |
| `y`                  | `ue`                 | Limited foreign-reference mapping |
| `œ`                  | `eu`                 | Limited foreign-reference mapping |

### Diphthongs and vowel sequences

| IPA         | Canonical respelling |
| ----------- | -------------------- |
| `eɪ`        | `ay`                 |
| `aɪ`        | `eye`                |
| `aʊ`        | `au`                 |
| `ɔɪ`        | `oy`                 |
| `oʊ`, `əʊ`  | `oh`                 |
| `ju`, `juː` | `ew`                 |

The canonical standalone mapping for `aɪ` remains `eye`.
When it follows a consonant in an open syllable, the vowel uses `y` or a familiar equivalent (`ˈmaɪ → MY`, `ˈhaɪ → HIGH`).
Common closed syllables use conventional rimes: `ˈlaɪn → LINE`, `ˈnaɪt → NIGHT`, and `ˈɹaɪd → RIDE`.
The usual ending for `/aɪld/` is `iled` (`ˈfaɪld → FILED`).
Use `ild` when the entire syllable onset respells as `ch`, `m`, or `w`: for example, `ˈtʃaɪld → CHILD`, `ˈɱaɪld → MILD`, and `ˈwaɪld → WILD`.
An onset that respells as `st` takes `yled` (`ˈstaɪld → STYLED`).
Safe consonant aliases participate in the same coda rule, so `ˈmaɪɫ` and `ˈmaɪl` both become `MILE`.
Ignored marks inside an otherwise empty optional group are discarded before choosing a PRICE spelling, so `ˈhaɪ(ː)` remains `HIGH`.
These spellings represent phonemes, not a dictionary lookup or a promise to reconstruct a word's original spelling.
An adjacent rhotic schwa, optionally divided by a period, is normalized to the existing `aɪər → ire` chunk, so `ˈwaɪ.ɚ → WIRE`.
This is a deliberate exception to explicit-boundary spacing for a rhotic vowel sequence.

The MOUTH vowel `/aʊ/` uses `au` in every context, including standalone inputs, following the vowel spelling shown in Dictionary.com's entries for [*flowering*](https://www.dictionary.com/browse/flowering) and [*out*](https://www.dictionary.com/browse/out).
For example, `ˈflaʊ.ɚ.ɪŋ → FLAU er ihng` and `ˈaʊ̯tˌbaʊnd → AUTbaund`.

Vowel length is not encoded in the respelling. A standalone length mark (`ː`) is accepted but does not change the canonical output, so pairs such as `i`/`iː` and `u`/`uː` share `ee` and `oo`.

## Rhotic vowels

The converter reads `r` as a separate consonant if a recognized vowel chunk starts immediately after it: compare `ɜr → ur` with `ɜri → uhree`.
The chunk can contain more than one symbol: `j` alone is a consonant (`ɜrj → ury`), but `ju` is a vowel chunk (`ɜrju → uhrew`).

Ordinary vowel-plus-`r` forms are compositional: use the canonical base-vowel spelling and append `r`.

| IPA         | Canonical respelling |
| ----------- | -------------------- |
| `ɑr`, `ɑːr` | `ahr`                |
| `ær`        | `ar`                 |
| `ɛr`        | `ehr`                |
| `ɪr`        | `ihr`                |
| `ɔr`, `ɔːr` | `awr`                |
| `ɒr`        | `or`                 |
| `ʌr`        | `uhr`                |
| `ʊr`        | `uur`                |

Familiar fused rhotic spellings remain explicit rather than being derived:

| IPA         | Canonical respelling |
| ----------- | -------------------- |
| `ɛər`       | `air`                |
| `ɪər`       | `eer`                |
| `aɪər`      | `ire`                |
| `ɔɪər`      | `oir`                |
| `ʊər`       | `oor`                |
| `aʊər`      | `auer`               |
| `ɜr`, `ɜːr` | `ur`                 |
| `jʊər`      | `ure`                |
| `ər`        | `er`                 |

For example, `/kɑr/` becomes `/kahr/`, `/stɔr/` becomes `/stawr/`, and `/pʊər/` becomes `/poor/`.

The fused `/aʊər/` chunk uses `auer` whether standalone or part of a larger input, as in `ˈpaʊər.fəl → PAUER fuhl`.
When the input marks a boundary before `/ɚ/` or `/ər/`, MOUTH retains that boundary, as in `ˈflaʊ.ɚ → FLAU er`.

## Consonants and affricates

Most familiar English consonants keep a direct spelling, including `b`, `d`, `f`, `ɡ` → `g`, `k`, `l`, `m`, `n`, `p`, `r`/`ɹ` → `r`, `s`, `t`, `v`, `w`, and `z`.

The main explicit consonant spellings are:

| IPA       | Canonical respelling |
| --------- | -------------------- |
| `tʃ`, `ʧ` | `ch`                 |
| `dʒ`, `ʤ` | `j`                  |
| `ʣ`       | `dz`                 |
| `ʦ`       | `ts`                 |
| `ð`       | `dh`                 |
| `θ`       | `th`                 |
| `ʃ`       | `sh`                 |
| `ʒ`       | `zh`                 |
| `ŋ`       | `ng`                 |
| `ŋk`      | `nk`                 |
| `ʍ`, `hw` | `wh`                 |
| `j`       | `y`                  |
| `x`       | `kh`                 |

Some narrow or legacy symbols are accepted as safe aliases when they collapse to the same unambiguous respelling: `ɦ → h`, `ɫ → l`, `ɱ → m`, `hw → wh`, `ʣ → dz`, `ʤ → j`, `ʦ → ts`, `ʧ → ch`, and `ɘ → uh`.

## Syllabic and non-syllabic marks

Syllabicity is structural, not decorative.

The syllabic marks U+030D and U+0329 can turn a consonant into a syllable nucleus. English-facing respellings give syllabic consonants a readable `uh` nucleus: `/ˈɹiːd͡ʒn̩/` becomes `/REEJuhn/`.

When a period or space directly precedes a syllabic consonant, the syllabic ending is joined to the preceding respelling without a space. For example, `/ˈɹɪð.m̩/` becomes `/RIHDHuhm/` and `/ˈsʌd.n̩/` becomes `/SUHDuhn/`. Inferred syllable boundaries keep the consonants before syllabic nuclei in the preceding stressed syllable, matching explicit-boundary casing.

The non-syllabic mark U+032F keeps a marked vowel component inside the preceding nucleus. This can affect stress propagation. For example, `ˈɛə̯` becomes `EHUH`, while the unmarked `ˈɛə` becomes `EHuh`.

## Nasal vowels and limited foreign support

This converter is not a general IPA transliterator. It supports the English inventory, a small set of safe aliases, and a limited foreign-reference set that has an explicit project respelling.

The supported nasal-vowel chunks are:

| IPA | Canonical respelling |
| --- | -------------------- |
| `ɑ̃` | `on`                 |
| `ɛ̃` | `an`                 |
| `ɔ̃` | `on`                 |
| `œ̃` | `un`                 |

Other explicit foreign-reference mappings include `x → kh`, `y → ue`, `œ → eu`, and `a → ah`.

These mappings are deliberate exceptions. A foreign or narrow phoneme is not accepted merely because it could be approximated by a nearby English sound.

## Ignored detail versus unsupported detail

Some phonetic detail is deliberately ignored because the canonical scheme does not encode it:

| Mark | Treatment                                |
| ---- | ---------------------------------------- |
| `ː`  | Vowel length is accepted but not encoded |
| `ʰ`  | Aspiration is ignored                    |
| `ˑ`  | Half-length is ignored                   |

Tie bars are normalized so affricates such as `d͡ʒ` and `t͡ʃ` resolve to their canonical chunks. Hyphens are treated as formatting and ignored.

Other meaningful distinctions are not silently discarded. Unsupported marks or phonemes cause conversion to fail. Examples include generic nasalization such as `ẽ`, voicelessness such as `n̥`, labialization such as `tʷ`, and unsupported phonemes such as `ʔ` or `q`. The smoke test logs these intentional rejections but does not classify them as converter regressions or append them to the failure issue. Unexpected errors, including malformed optional groups, still fail the smoke test.

The same rule applies to lossy foreign approximations. Distinct sounds such as `ɾ`, `ç`, `χ`, `ʁ`, `ɥ`, `ɯ`, or `ø` are rejected rather than silently rewritten as a different English phoneme.

An unsupported input reports the offending symbol, for example:

```text
ẽ contains unsupported symbol(s) around: "̃".
```

## Representative examples

| IPA              | Canonical respelling | Rule illustrated                              |
| ---------------- | -------------------- | --------------------------------------------- |
| `/ʍɛn/`          | `/whehn/`            | Consonant spelling                            |
| `/d͡ʒʌd͡ʒ/`        | `/juhj/`             | Tie-bar affricates                            |
| `/kɑr/`          | `/kahr/`             | Ordinary rhotic vowel                         |
| `ˈstrɪkt`        | `STRIHKT`            | Primary stress                                |
| `ˈæbˌstrækt`     | `ABstrakt`           | Secondary stress ends primary capitalization  |
| `kæt.ər.pɪl.ər`  | `kat er pihl er`     | Explicit syllable spacing                     |
| `/səˈl(j)uːʃən/` | `/suhL(Y)OOshuhn/`   | Optional segment                              |
| `/ˈɹiːd͡ʒn̩/`      | `/REEJuhn/`          | Syllabic consonant                            |
| `/ˈɹɪð.m̩/`       | `/RIHDHuhm/`         | Boundary suppressed before syllabic consonant |
| `ˈɛə̯`            | `EHUH`               | Non-syllabic vowel component                  |
| `ɑ̃`              | `on`                 | Supported nasal vowel                         |
| `tʰ`             | `t`                  | Deliberately ignored aspiration               |

## Maintaining the scheme

The canonical scheme is intentionally singular: the converter does not choose among multiple output styles.

When changing a canonical mapping or formatting rule:

1. Update the implementation.
2. Update or add a representative case in [`scheme-conformance.test.ts`](../src/scripts/scheme-conformance.test.ts).
3. Update this document when the written rule or examples change.

This keeps the prose, executable contract, and converter behavior aligned.
