+++
title = "+Profiles"
+++

Proofreader/contributor profiles for the dyumatsyAH team and past contributors (every contributor with more than 4 PRs across vishvAsa sites). Each profile lists recurring mistakes, **recent first, one row per mistake**, plus agent review mistakes / calibration notes, updated every time an LLM review is ordered.

- Current team (`dyumatsyah`):
  - [kishorsharma77](kishorsharma77)
  - [Vidyadharbhat](Vidyadharbhat)
  - [ShrutiShidhaye](ShrutiShidhaye)
  - [mrunaldatar](mrunaldatar)
- Past contributors:
  - [joshi1004](joshi1004)
  - [surekhasamskrit](surekhasamskrit)
  - [veeravijaya](veeravijaya)
  - [Veerasimha](Veerasimha)
  - [shruthivis](shruthivis)
  - [rigvedi0208-collab](rigvedi0208-collab)

## Overall team error profile

_Aggregated across the current team's individual profiles (past contributors' pages are linked above for detail). One row per mistake type, ordered by the most recent occurrence; updated together with the individual pages every time an LLM review is ordered. Last updated: 2027-01-02 (through rAmAnujIyam#526, #528, purANam_vaiShNavam#372 & mahAbhAratam#197)._

| Latest | Mistake (who) | Evidence PRs |
|---|---|---|
| 2027-01-01 | **Hyphen / space / sandhi / anusvāra / citation / footnote-placement mishandling**: space inside `(रा. सुं. ३८. ३५)`, stray `, -` & spurious `१५` (`01:8907`), orphan `)` on next line (`01:8937`) (Vidyadharbhat, #528); spaces destroyed (`नलोपस्त्विहेति`, `त्वंशुशब्दः`, `षस्सः`, `त्वस्तद्धितः`, `पचादिपाठादच्`, `आल्लोपे`), `।` / `,` spacing slips (mrunaldatar, #197); missing space before `(` / after `—` & double space after `=`, `( रा॰ अ॰ ६८.१४,)`, `सो ऽत्रागत्य` (#526); `नीवारोत्तुङ्गे-तिरुवण्वण्डूरि`, `-तद्व-दूतानाम्`, mid-word footnote `तदुक्तशब्द[^2_0_15]स्यैतेषाम्` (kishorsharma77, #525); `**भुवं लिखन्ती** **अञ्जनेनाविलैर्**`, `रामावतारे इवात्रापि` (ShrutiShidhaye, #372); earlier PRs | rAmAnujIyam#528, #526, #525, #522, #520, #519, #517, #515, #513, #511, #481, #475; purANam_vaiShNavam#372, #370, #360, #361; mahAbhAratam#197, #195, #192, #187, #176 |
| 2027-01-01 | **Unresolved markup left standing + junk lines** (`""`, `[[OLD\|NEW]]`, `\|`-separated double readings) or **wrongly resolved `[[OLD\|NEW]]` / print misreading**: `मुक्तैश्वर्य` misread as `म्क्त्य्-ऐश्वर्य`, `कैमुत्य` misread as `कैमुतिक` (Vidyadharbhat, #528); earlier PRs | rAmAnujIyam#528, #525, #521, #517, #514, #513, #511, #510, #509, #504 |
| 2026-12-30 | **Bulk/regex over-correction, blind copying, doubled words & moved/residual OCR typos**: `कित् कित्त्वान्`, `सागरोदरानुप्रान्तं` (#197); leftover `निह्नान्य्`, `दूत-सम्प्रेणासामर्थ्यं`, `नाशयितुम`, `स्थानुमत्तमम्`, `उक्त अन्तादौ`, `वीत-रागात्`, stray `\|` (#526); `दृढम् अवलोक्यम्योक्तानि निह्नान्य्`, `स्खलन पर्याटत्` & `संद्विद्धम्`, `किलाइयम्`, `द्रावतन्ति`, `स्त्रियमाणा`, `एैकः`, `मूक्ष्म`, Thai `ย`, stray `\|` / `? ।` (#525); fix applied only at the flagged spot instead of सर्वत्र (kishorsharma77, ShrutiShidhaye, mrunaldatar) | mahAbhAratam#197, #192, #189, #187; rAmAnujIyam#526, #525, #522, #519, #504, #511, #513, #515; purANam_vaiShNavam#370, #360, #361 |
| 2026-12-30 | **Sync loss (signature fault)**: editing a stale fork overwrote the maintainer's own committed edits (mrunaldatar #197 initial commit, restored in `ca948c08`; ShrutiShidhaye; Vidyadharbhat) | mahAbhAratam#197; purANam_vaiShNavam#351, #360; rAmAnujIyam#509 |
| 2026-12-30 | **Page markers `[[P…]]` renumbered, duplicated, disordered, misread, or placed mid-sentence / mid-verse / on `<summary>`** instead of at paragraph breaks (kishorsharma77, Vidyadharbhat) | rAmAnujIyam#526, #525, #522, #521, #520, #519, #518, #515, #514, #513 |
| 2026-12-29 | **Bold (`sthūlatā`) pratīka markup stripped** from commentary lemmata (ShrutiShidhaye) | purANam_vaiShNavam#372, #370, #360 |
| 2026-12-29 | **Unresolved markup left standing + junk lines** (`""`, `[[OLD\|NEW]]`, `\|`-separated double readings) or wrongly resolved `[[OLD\|NEW]]` (Vidyadharbhat, kishorsharma77) | rAmAnujIyam#525, #521, #517, #514, #513, #511, #510, #509, #504 |
| 2026-12-29 | **Provenance tags `[यान्त्रिकम्]` / `(यान्त्रिक-पाठः)`** removed prematurely or left against instruction (Vidyadharbhat, kishorsharma77, mrunaldatar) | rAmAnujIyam#525, #521, #513, #514, #515; mahAbhAratam#192 |
| 2026-12-29 | **Abbreviation/letter slips**: `॰` confused with `०`; `ळ` dropped from Dravidian names (kishorsharma77) | rAmAnujIyam#525, #511 |
| 2026-12-26 | **Footnote labels broken**: duplicate `[^n]:` / `[^m…]` definitions, unused definitions without inline refs, dangling refs / `:`-spacing slips after renumbering/moving (kishorsharma77, Vidyadharbhat, ShrutiShidhaye) | rAmAnujIyam#522, #521, #519, #517, #518, #515, #513, #475; purANam_vaiShNavam#370 |
| 2026-12-26 | **Content deleted, moved, truncated, or reordered** without necessity (lines, colophons, insertions), and not noticed because only VSCode was checked, not GitHub *Files changed* (Vidyadharbhat, kishorsharma77, mrunaldatar) | rAmAnujIyam#521, #505, #509, #511, #513; mahAbhAratam#192 |
| 2026-12-21 | **Long-quotation `> ` markup stripped or omitted** (kishorsharma77, Vidyadharbhat) | rAmAnujIyam#517, #513, #489 |
| 2026-12-19 | **Doubt protocol breached**: doubtful readings with no `[[??]]`/`?` or without the source image visible in the PR thread; doubt not posted in Discussions Q&A (Vidyadharbhat, ShrutiShidhaye, kishorsharma77, mrunaldatar) | rAmAnujIyam#517, #514, #510, #505, #504, #495, #491; purANam_vaiShNavam#365, #360, #356; mahAbhAratam#192 |
| 2026-12-16 | **Proceeding without answering earlier threads / maintainer permission** after corrections were demanded (kishorsharma77, ShrutiShidhaye, mrunaldatar) | vedAH_yajuH#967, #968; rAmAnujIyam#504, #511, #513; purANam_vaiShNavam#360, #361; mahAbhAratam#192 |
| 2026-12-13 | **Tamil special letters lost** in resolutions, e.g. `ṉ` (Vidyadharbhat) | rAmAnujIyam#514 |
| 2026-12-11 | **Maintainer questions left unanswered** / promise-replies without inserting the fix (ShrutiShidhaye, mrunaldatar) | purANam_vaiShNavam#351, #360, #365, #369; mahAbhAratam#192 |
| 2026-12-11 | **Blind copying of machine/OCR/old-print text** or of the maintainer's own words without understanding; false excuse of "copy exactly as in the book" (mrunaldatar, ShrutiShidhaye) | mahAbhAratam#187, #189, #191, #192, #195; purANam_vaiShNavam#360 |
| 2026-12-11 | **Compound analysis (vigraha) not supplied**; `iti` wrongly bolded in quotation markup (ShrutiShidhaye) | purANam_vaiShNavam#369 |
| 2026-11-27 | **Additions beyond the mūla** and other-edition readings asserted without showing them (ShrutiShidhaye) | purANam_vaiShNavam#348, #360, #361 |
| 2026-11-14 | **Claiming "परिष्कृतम्" without sending a PR**; ignoring communicated instructions (kishorsharma77) | rAmAnujIyam#455, #458 |

## General errors (all contributors)

_Maintainer complaints collated from PR comments. This is the single canonical list (the `review` skill refers here); updated together with the profiles on every review. Last updated: 2026-12-22 (through rAmAnujIyam#517, #518 & purANam_vaiShNavam#370)._

- **Continuing without correction**: after correction requests, the contributor keeps working/sends more PRs instead of fixing, reporting, and awaiting vvasuki's permission when explicitly required (`मद्-अनुज्ञाम् प्रतीक्षताम्` — Kishor #511/#504, Vidyadhar #509, Shruti #361, Mrunal #192); likewise starting new PR work before replying to old-thread comments (Kishor Discussions #27 / vedAH_yajuH#930–#933).
- **Fixing only the flagged spot**: maintainer repeatedly clarifies सर्वत्र means *also* everywhere else similar, and demands a full re-check + report (`एवम् अन्यत्रापि`, Mrunal #192, Kishor #511, Shruti #361/#369).
- **No sync before editing → maintainer edits overwritten / lines lost**: edits are based on a stale fork, deleting vvasuki's committed corrections (Shruti #351/#360; Vidyadhar #509 `मत्कृतपरिष्कारालाभेन`). Audit must be on GitHub **Files changed**, not VSCode alone (Vidyadhar #509/#505).
- **Doubt-protocol failures**: `[[??]]`/`?` without a source image actually visible in the PR thread; doubt not posted/linked in the dyumatsyAH Discussions Q&A (Shruti: fresh thread per doubt, link must be shown); `??` markers silently removed (Shruti #348); doubtful readings asserted with no marker at all (Vidyadhar #495); replying with a promise instead of inserting the fix, or not stating what was done (Shruti #360/#365).
- **Claiming "corrected" without sending a PR**, next-day sending of previous-day work, ignoring Telegram/Discussions instructions (Kishor #458/#455).
- **Deletions and reordering without necessity**: lines/blocks deleted (Vidyadhar #505/#509, Shruti #360), content moved (`वितीयस्थानान् निष्कास्य … प्रथमस्थाने स्थापितम्। मैवम्। स्थानपरिवर्तनम् मा भूत्`, Vidyadhar #505); maintainer demand is restore in place and preserve positions.
- **Bulk/regex "corrections" too broad**: careless regex touches unrelated words across many files/commentaries; must be reverted everywhere and regex used `अत्यन्तजागरूकतया` (Kishor #504/#511).
- **Mechanical copying without understanding**: OCR/yantra text copied including its errors (wrong sandhi splits, dropped letters); invoking "transcribe exactly as in the book" is explicitly rejected — `अन्धवद् ग्रन्थानुसरणं नेति` was already discussed (Mrunal #192/#195). Likewise vvasuki's own words must not be inserted literally without understanding (Mrunal #191: `यत् किञ्चिद् अहं वदामि, अवगत्यानवगत्य वा न स्थापनीयम्`).
- **Hyphen/space/sandhi punctuation**: `-` only inside a samāsa, spaces around `-` otherwise (`समासाभावे -चिह्नम् परितो रिक्तावकाश इष्यते`, Kishor #511; `-चिह्नं समासमध्ये हि योग्यम्`, Kishor #475; Mrunal #187); no hyphen after upasargas (`उपसर्गेभ्यः परं -चिह्नं न स्यात्`, Vidyadhar #517); sandhi joined/split deliberately and matching the source (Mrunal passim; Shruti #360 `अत आह इत्येव सन्धौ। पुनर् यन्त्रपाठ एव साधुः।`); comma inserted where sandhi does not occur (Shruti #361, Kishor #475 `, iti कुतः?`); colon-like (visarga-like) sign never used for a dash in Devaṇāgarī text (Mrunal #186 — the en-dash `–` itself is desired there); anusvāra not substituted for `ṅ` etc. (Kishor #481 `कुरंग-पुर इति न साधु … ङकारादिस्थाने नानुस्वारः`).
- **Quotation markup**: long quotation shown only with `> ` (Kishor #489, Vidyadhar #517); `iti` is not part of the quotation so it takes no bold (Shruti #369); vigraha/compound analysis must be supplied on request (Shruti #369 `यद्-वाञ्छया इति समस्तपदम्। … विग्रहवाक्यम् अपि।`).
- **Nothing beyond the mūla**: no additions without source basis; other-edition/variant readings must be cited, not silently substituted (Shruti #361/#348 `संस्करणान्तरे किम् अस्ति?`). Same doctrine for non-team contributor `shruthivis` (rAmAyaNam #24: if the meaning would have to change, just mark `[[??]]` so readers may doubt).
- **Marker discipline**: page numbers `[[P…]]` and footnote labels belong where the source/rules place them — watch for page markers/footnote labels being renumbered, duplicated, disordered, or deleted during bulk cleanup (observed across #513/#515/#517/#518/#370); every footnote in a file must have a unique label (`एकस्यां सञ्चिकायाम् भिन्न-पादटिप्पन्योः भिन्नैव सङ्ख्ये स्याताम्`, Vidyadhar #517) and an inline ref (`पादटिप्पनी केन सम्बध्येत? क्व दर्श्येत।`, Vidyadhar #517); verify against the source pagination before accepting any renumbering. **Exceptions: (1) scripture-citation numbers being changed or transplanted between files is expected, sanctioned work — do NOT flag citation changes/transplants as errors** (maintainer confirmed for Kishor #513, 2026-12-13); **(2) mid-word critical-apparatus footnote refs (e.g. `गुरु[^m123]र्हरिः`) and surrounding span refs (e.g. `[^m104]मय्यकामाय[^m104]`) are allowed for `bhAgavatam`/critical apparatus — do NOT object to either** (maintainer confirmed for Shruti #370, 2026-12-14).
- **Edits inside `js_include` blocks instead of included files**: be wary of changes made directly inside `<div class="js_include" ...>...</div>` host-file blocks rather than in the canonical included source file — those edits get overwritten when includes refresh and should be made in the included file instead.

## Agent review mistakes & calibration notes

_Cross-contributor false positives and calibration rules learned from past agent reviews (for per-contributor cases see each contributor's profile). Last updated: 2027-01-02 (through mahAbhAratam#197, rAmAnujIyam#526 & #528)._

- **Blank chapter-end pages, `मूलम्`-origin notes, and valid readings differing slightly from OCR `[[OLD|NEW]]`**: ask neutrally if a missing `[[Pnnn]]` between files is a blank page (`P195`), check if an omitted note was `मूलम्`-origin (`[^26_1]`), and do not flag grammatically valid phrases matching print just because they differ slightly from the machine `NEW` hint (`क्षीराब्धौ श्रीर् यथा जाता` vs `क्षीराब्धेर्जाता`) ([Vidyadharbhat](Vidyadharbhat), `rAmAnujIyam#528`, 2027-01-01).

- **Account for boundary sandhi (incl. *anunāsika* sandhi like `निहतत्वान् नेट्` ← `निहतत्वात् + नेट्`, Pāṇini 8.4.45) and technical synonyms (`निहत` = *anudātta*)**: never flag a valid sandhi-altered nasal word ending as an OCR typo or trust a machine `[[OLD|NEW]]` suggestion without checking the following word ([mrunaldatar](mrunaldatar), `mahAbhAratam#197`, 2026-12-31).
- **Only the 22 Pāṇinian *upasargas* (`प्र`..`उप`) disallow hyphens**: `कु` (e.g., `कु-दृष्टिः`) is NOT an upasarga, so never flag `कु-X` hyphenation ([Vidyadharbhat](Vidyadharbhat), `rAmAnujIyam#528`, 2026-12-31).
- **Do not bundle multiple lines/files into one inline comment**: anchor a separate inline comment directly on each distinct in-diff line (`:293`, `:297`, `:144`, etc.) instead of grouping them into one numbered comment (`mahAbhAratam#197`, 2026-12-31).
- **Never flag untouched sibling commentaries (`व्याख्यानान्तरम्`)**: check which `<details>` commentary block(s) the PR actually edits in each file; do not flag unresolved `[[OLD|NEW]]` or `(यान्त्रिक-पाठः)` inside other, untouched commentaries in the same file ([kishorsharma77](kishorsharma77), `rAmAnujIyam#515`, 2026-12-17).
- **Do not assert literal-print quirks (`!।`, `?!`, `=`, unusual gloss forms) as typos without the scan**, and do not suggest changing `च`-conjoined singulars (`सञ्जातौ कोपाग्निर्विरहाग्निश्च`) into a dual dvandva; cross-check `ऽनगागत्य`-style OCR against English translations when available, and re-verify small screenshot crops before suggesting exact replacements ([kishorsharma77](kishorsharma77), `rAmAnujIyam#515`, `#519`, `#525`, `#526`, 2026-12-30).
- **Always re-check the latest `headRefOid` commits before finalizing/submitting** a pending review ([kishorsharma77](kishorsharma77), `rAmAnujIyam#515`, 2026-12-17).
- **Known sanctioned patterns (do not flag)**: scripture-citation renumbering/transplants ([kishorsharma77](kishorsharma77), `#513`); mid-word and span-surrounding critical-apparatus footnote refs in `bhAgavatam` ([ShrutiShidhaye](ShrutiShidhaye), `#370`).
- **Maintainer-edited/deleted draft findings**: see [kishorsharma77](kishorsharma77) (`#513`) and [Vidyadharbhat](Vidyadharbhat) (`#514`, `#523`) before reviewing their PRs.
- **Triple `""` bookmark in Vidyadharbhat PRs**: Vidyadhar intentionally uses three `""` lines (`""\n""\n""`) to mean *"I've only proofread until here"* — never flag them as OCR junk ([Vidyadharbhat](Vidyadharbhat), `rAmAnujIyam#523`, 2026-12-27).

Back to [प्रोफ़ाइलानि](..)
