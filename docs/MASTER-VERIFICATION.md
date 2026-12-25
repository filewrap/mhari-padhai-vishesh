# Master Verification — Rajasthan History Registry

Independent verification from the files themselves:
`mhari-padhai-vishesh/data/registry.json` (master) and
`mhari-padhai-vishesh/data/dynasties/<id>/registry.json` (35 dynasty files).
Method: recomputed every branch `person_count`, every `persons` array length,
every dynasty `total_person_count`, group totals, duplicate persons
(normalised-name matching + title-stripped matching + id matching, then manual
review of every repeated name against reign dates and house), reign-date span,
and disputed/probable flags. No commit/push made.

## Verdict on musie's claim

Claim: 35 dynasties/powers, 84 branches, 1145 branch-person entries
(inside 622, india 215, outside 284, frame 24).

- **35 dynasties/powers: CORRECT.** Master lists 35, all `registry-done`,
  exactly 35 dynasty directories, no extras, none missing.
- **84 branches: CORRECT as a raw count, with a footnote.** 3 of the 84 are
  empty link-only branches in chauhan-ajmer (songara-jalore-link,
  hada-bundi-kota-link, deora-sirohi-link, all person_count 0, deliberately
  not double-counted). Branches that actually carry persons: **81**.
- **1145: CORRECT as the sum of dynasty `total_person_count` values, but it
  is NOT "branch-person entries".** Branch entries (sum of branch
  person_counts = sum of persons-array lengths) total **1160**. The 15
  difference is two dynasties whose totals already dedupe within-dynasty
  overlaps: British 72 branch entries → 58 unique persons (14 dual-office
  holders), Jhala 14 branch entries → 13 distinct persons (Madan Singh II in
  both lists). Both files state this in their count_scope; it is not an error.
- **Group totals 622 / 215 / 284 / 24: CORRECT** under the master registry's
  group assignment (inside 11 dynasties/32 branches, india 8/19, outside
  15/28, frame 1/5). One classification conflict: tonk's own file says
  group `inside-rajasthan`, master counts it `outside`. If Tonk (9) moved
  inside, totals would be inside 631, outside 275. All other file-vs-master
  group differences are synonyms only (inside-rajasthan / Inside Rajasthan /
  inside_rajasthan / inside; outside-india; integration-frame).

## Per-dynasty arithmetic

Every dynasty: master person_count = file total_person_count.
Every branch: person_count = persons array length. **Zero exceptions.**
Only two dynasties where total_person_count ≠ branch sum, both documented
dedupes (jhala, british, above). All other 33 match exactly.

| dynasty | group | branches | total | branch sum |
|---|---|---|---|---|
| gurjara-pratihara | inside | 3 | 37 | 37 |
| guhila-sisodia | inside | 7 | 182 | 182 |
| chauhan-ajmer | inside | 6 (3 empty links) | 59 | 59 |
| hada-chauhan | inside | 2 | 43 | 43 |
| deora-chauhan | inside | 1 | 34 | 34 |
| songara-chauhan | inside | 1 | 7 | 7 |
| rathore | inside | 3 | 84 | 84 |
| kachhwaha | inside | 3 | 79 | 79 |
| bhati | inside | 1 | 38 | 38 |
| jadaun | inside | 2 | 46 | 46 |
| jhala | inside | 3 | 13 | 14 (1 overlap deduped) |
| mauryan | india | 1 | 9 | 9 |
| gupta | india | 4 | 29 | 29 |
| pushyabhuti | india | 1 | 7 | 7 |
| parmar | india | 5 | 65 | 65 |
| solanki | india | 2 | 17 | 17 |
| rashtrakuta | india | 2 | 20 | 20 |
| jat-houses | india | 2 | 42 | 42 |
| maratha | india | 2 | 26 | 26 |
| indo-greek | outside | 3 | 36 | 36 |
| shaka | outside | 3 | 30 | 30 |
| kushan | outside | 2 | 14 | 14 |
| huna | outside | 2 | 13 | 13 |
| arab | outside | 2 | 30 | 30 |
| ghaznavid | outside | 1 | 18 | 18 |
| ghurid | outside | 3 | 21 | 21 |
| mamluk | outside | 1 | 11 | 11 |
| khalji | outside | 2 | 6 | 6 |
| tughlaq | outside | 1 | 11 | 11 |
| sayyid | outside | 1 | 4 | 4 |
| lodi | outside | 1 | 3 | 3 |
| mughal | outside | 1 | 20 | 20 |
| tonk | outside (file: inside) | 2 | 9 | 9 |
| british | outside | 3 | 58 | 72 (14 overlaps deduped) |
| integration | frame | 5 | 24 | 24 |
| **TOTAL** | | **84 (81 non-empty)** | **1145** | **1160** |

## Duplicate persons and unique-person estimate

Confirmed duplicates (same person, counted more than once in the 1160 entries):

1. **British dual-office holders — 14** (AGG Rajputana + Chief Commissioner
   Ajmer-Merwara simultaneously): Keatinge, Pelly, Bradford, Walter, Trevor,
   Crosthwaite, Martindale, Colvin, Manners Smith, Holland, Patterson,
   Reynolds, Ogilvie, Lothian. Already deduped in British total 58.
2. **Jhala — 1**: Madan Singh II (Kota dewan + first Jhalawar ruler).
   Already deduped in Jhala total 13.
3. **Guhila-Sisodia — 1, NOT deduped**: Samanta Singh (early-guhila,
   1172–1179) = Samant Singh (dungarpur, 1179–1192), same person per the
   file's own total_person_count_note. Sisodia 182 is branch entries;
   unique = 181.
4. **Integration frame — 21 of its 24 entries duplicate dynasty-list
   persons**: Tej Singh Prabhakar (Alwar/Kachhwaha), Brijendra Singh
   (Bharatpur/Jat), Udai Bhan Singh (Dholpur/Jat), Ganesh Pal Deo
   (Karauli/Jadaun), Chandraveer Singh (Banswara/Sisodia), Bahadur Singh
   (Bundi/Hada), Laxman/Lakshman Singh (Dungarpur/Sisodia), Harish Chandra
   Singh (Jhalawar/Jhala), Sumer Singh (Kishangarh/Rathore), Bhim Singh II
   (Kota/Hada), Ram Singh II (Pratapgarh/Sisodia), Sudarshan Dev Singh
   (Shahpura/Sisodia), Faruq Ali Khan + Ismail Ali Khan (Tonk), Bhupal Singh
   (Mewar/Sisodia), Man Singh II (Jaipur/Kachhwaha), Hanwant Singh
   (Jodhpur/Rathore), Sadul Singh (Bikaner/Rathore), Jawahir Singh +
   Girdhar Singh (Jaisalmer/Bhati), Tej Ram Singh (Sirohi/Deora).
   Only 3 integration entries are unique to the frame: Rajendra Singh
   (Neemrana), Harendra Singh (Kushalgarh), and the Lawa head placeholder
   (name unverified — a person-slot, not a named person).

All other repeated names (122 title-stripped name groups) are different
people in different houses/centuries — checked individually against reign
dates (e.g. seven Pratap Singhs, five Bhim Singhs, Vakpatiraja I Chauhan vs
Parmar, Rao Suja Rathore vs Shekhawat, Neemrana Rajendra Singh ≠ Jhala
Rajendra Singh). Cadet-house founders were checked and are not double-listed
in parent houses (Kirtipala, Rao Deva, Shekha, Govindaraja IV each appear
once; Chauhan link branches are empty by design).

Possible-but-unproven duplicates (not subtracted): Parmar Vijayaraja of
Jalore (1103–1109) vs Vijayaraja of Vagad (attested 1108/09); Sisoda
Prithvipala "variant entry" vs Nadol Prithvipala (1080–1090); Deora Rao
Salkha (undated) vs Rathore Rao Salkha (d.1374); Bhinmal-Kiradu segment vs
Abu ancestors (file claims the 4 counted are a distinct segment).

**Unique-person estimate: 1160 entries − 14 British − 1 Jhala − 1 Sisodia
− 21 integration = 1123 unique persons** (1122 named + 1 unnamed Lawa slot),
± a few if any unproven duplicates above resolve as same person.
Equivalently: 1145 dynasty-total sum − 1 Sisodia − 21 integration = 1123.

## History span

- Earliest dated reign start: **Chandragupta Maurya, c.322 BCE**
  (mauryan). Next earliest Demetrius I c.200 BCE (indo-greek).
- Latest ruling reign end: **1950** (Girdhar Singh of Jaisalmer, bhati;
  Tej Ram Singh of Sirohi, integration).
- Latest entries overall are titular heads, open-ended to the present:
  Chandrajit Singh of Jhalawar (from 24 Apr 2004, reign_end "present") and
  Aftab Ali Khan of Tonk (from 1994, present titular head).
- Span, ruling persons only: c.322 BCE – 1950 CE ≈ **2,271 years**.
  Including titular heads: c.322 BCE – present ≈ **2,347 years** (to 2026).
  Both ends are circa/open; homepage should say "about 2,270 years of rulers,
  titular heads to today" or equivalent, not an exact figure.

## Disputed / probable inclusions

Flagging is inconsistent across files, so no single exact count exists.
What the fields support:

- `uncertain: true` person flag: 59 entries, all in chauhan-ajmer — but
  there it marks circa reign dates for all 59, not disputed existence.
- Name itself carries disputed/probable/uncertain/unverified: 13 entries —
  Kalabhoja/Bappa Rawal (identity), Banswara Man Singh, Thakur Man Singh
  Chauhan (unverified usurper), Khanadeo + Kalyan Singh (disputed
  non-rulers), Pahar Singh, Jaykrishna, Mahipal Singh I, Ranasimha,
  Samantasimha of Nadol (probable), Yazid ibn Irar, Firuz Shah Zafar,
  Lawa head (unverified name). Plus Prithvipala variant entry.
- Whole disputed branch: gupta/disputed-collateral = 5 (Kacha, Ramagupta,
  Ghatotkachagupta, Vainyagupta, Bhanugupta).
- Documented in count notes but not name-flagged: Heraios (kushan, disputed;
  13 certain of 14), British Elliot + Lyall (disputed AGGs, inside the 58),
  Huna coin-only Lakhana Udayaditya + Aduman, Tughlaq 3 claimants inside
  the 11 (constructed count, not consensus), Rathore Biram/Indra
  disputed/parallel, Banvir usurper inside Mewar 33, Toghrul usurper inside
  Ghaznavid 18, Durjan Sal usurper + 2 regents inside Bharatpur 20.
- Deliberately NOT counted, named in files: shaka uncertain_persons 3
  (Isvaradatta, Sridharavarman, Ushavadata), indo-greek 6 borderline
  Bactrian rulers, mughal 5 claimants, lodi claimants, parmar 4 named
  non-reigning dynasts, ghaznavid 4 pre-dynastic governors, Alwar Balwant
  Singh, British acting holders.

Honest summary: roughly **25–30 of the 1123 unique persons** are
existence/status-disputed or probable inclusions kept so nobody is dropped;
the exact number depends on definition because flagging conventions differ
per dynasty file. Homepage must not state a precise disputed count without
adopting one definition first.

## Scope limitations affecting the total

- **Shekhawati thikanas (kachhwaha/shekhawat, 34): major list only** —
  founding line, sept-founders, complete Sikar (11) and Khetri (11). File's
  own scope_note: "NOT every Shekhawati thikana ruler; full list would run
  to several hundred and needs archival work." This is the largest known
  undercount; the true person total is several hundred higher if every
  thikana ruler is ever added.
- **Bhati Pugal cadet line not counted** (Rao Kelana from 1414, premier
  Bikaner thikana; separate registry needed). Kapurthala/Phulkian offshoots
  are origin claims, not proven cadet lines.
- **Jadaun early list**: numbered 1st–23rd list not recoverable; early names
  may include collateral/duplicated persons (file warns do not assign
  numbers). Possible small overcount inside the 46.
- **Dholpur Gohad phase**: 16 names from a 17-name chronology, total "not
  safely countable", early dates traditional.
- **Parmar Bhinmal-Kiradu**: genealogy damaged/incomplete, names lost; only
  a 4-person distinct segment counted. Jalore Visala's successors unknown.
- **Guhila early list**: conventional 42; inscription lists have 44 numbered
  entries (Bappa separate + extra Vairisimha). Banswara names partly
  unverified pending Ojha primary check.
- **Indo-Greek 36** is the conventional Bopearachchi-based count; file says
  "over 30" is the safest general wording. **Mughal 20** vs 18-count lists.
  **Huna 13** is an extended tier (2 India-relevant, 6 core coin-named).
- Titular heads after 1948/49 are included for Jhala (2), Tonk (2) and
  implicitly Jadaun/Jat (titular-to dates in reign_end) but not
  systematically for every house — post-merger coverage is uneven.
- NCERT/RBSE official text was not accessed first-hand in most dynasty
  passes (files mark this); counts rest on the sources each file cites.

## Numbers safe for the homepage

- 35 dynasties/powers; 81 person-carrying branches (+3 link branches).
- 1,160 branch-person entries; 1,145 sum of dynasty totals;
  **about 1,123 unique persons** (state as approximate).
- Group entries (master assignment): inside 622, india 215, outside 284,
  frame 24 — with Tonk classification decided one way or the other first.
- Span: c.322 BCE to 1950 for rulers (about 2,270 years), titular heads to
  the present.
- Do not publish: exact unique count, exact disputed count, or "1145
  branch-person entries" (wrong label — 1145 is the dynasty-total sum).
