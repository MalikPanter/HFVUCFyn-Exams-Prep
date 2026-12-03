# AI-agent instructions — HFVUC Fyn Exams Prep

This is a **public research/documentation repository** for private, student-controlled HF exam prep. The student experience is ChatGPT + their preferred storage, with **searchable offline PDF outputs**. This repo must **never** store student documents or operate a private data-collection service.

## Research mission

Research and document the official requirements for **every relevant HF subject and level**, including:
- **Toårigt hf**, with mandatory subjects, NF and KS as their own exam frameworks.
- **Hf-enkeltfag** and differences from the two-year HF curriculum.
- **Valgfag** (levels/language variants) and references to other official curricula where applicable.
- **Skriftlige, mundtlige, interne, eksterne and praktiske delprøver**.
- **Bedømmelseskriterier, faglige mål, prøveformer, tilladte hjælpemidler**, and teaching-description relevance.

Work can be divided across independent research tracks (see GitHub issues), but **no background agent is currently implied to be running** merely because this file exists.

## Source priority

1. Official [toårigt hf](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/fag-og-laereplaner/hf-laereplaner/) curricula.
2. Official [hf-enkeltfag](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/fag-og-laereplaner/hf-e-laereplaner/) curricula.
3. Official [valgfag](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/fag-og-laereplaner/valgfag-laereplaner/) curricula.
4. Official [exam rules](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/proever-og-eksamen/generelle-regler-om-proever-og-eksamen/) and [help-aids overview](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/proever-og-eksamen/afholdelse-af-proever/hjaelpemidler-til-gymnasiale-proever/).
5. Official [censor information](https://uvm.dk/uddannelse-til-unge/gymnasiale-uddannelser/proever-og-eksamen/censor-og-bedoemmelse-af-proever/) and [teaching-description guidance](https://uvm.dk/media/l3qp5ayr/260304-vejledning-til-studieplan-og-undervisningsbeskrivelser-paa-de-gymnasiale-uddannelser.pdf).
6. School-specific practical [HF & VUC FYN exam information](https://www.vucfyn.dk/studieinfo/eksamen/hf-eksamen/).

Only treat a source as **verified** after actually opening and checking it. Link to the original official document. Do not paste full copyrighted documents into the repository.

## Required per-subject output

Create or improve `subjects/<slug>-<level>/README.md` or a specific combined-faggruppe profile, using [SUBJECT_TEMPLATE.md](templates/SUBJECT_TEMPLATE.md).

For **each** variant, document:
- Fag, niveau, track (toårigt hf, hf-enkeltfag, valgfag), effective curriculum **year** and whether its applicability to a student cohort is verified or unknown.
- Official curriculum link, guidance link, date of your verification.
- **Faglige mål**, identified by section.
- **Prøveform** and distinct written/oral/practical/internal/external exam components.
- **Bedømmelseskriterier** with exact official section. Give a student-friendly explanation, not a made-up scoring rubric.
- Special requirements (e.g. experiments, sources, group presentation, digital tools) only as directly supported.
- Allowed exam materials, checked against the **latest applicable** official help-aids overview.
- What to collect from a student's private material (e.g. exercises, experiments, books, **undervisningsbeskrivelse**).
- Unresolved questions, validity/transition restrictions, source URLs and a clear research status.

Mark `SOURCE-VERIFIED EXAMPLE — NOT VERIFIED FOR A SPECIFIC STUDENT` if the curriculum is read but applicability to the student's cohort is unknown.

## Hard safety and quality rules

- **Never read, modify, publish, delete, rename, move, or copy private student files into this public repo.**
- Never modify original student documents or previous PDF reports. Student PDF outputs are new and timestamped.
- Do not invent page numbers, exam questions, exam durations, censor preferences, tools, grades, or missing material.
- **Mere topic coverage is not equivalent to ability to meet a learning goal.** Analyze skills, methods and criteria.
- **HF-e courses are not automatically the same as the two-year HF faggruppe components.**
- Never assume the newest curriculum automatically applies to an older cohort.
- **Censor's focus is not free speculation**: distinguish binding criteria, non-binding guidance and practice suggestions.
- Keep classroom descriptions separate from overall legal curriculum requirements.
- If an official source is inaccessible or not current, flag `NOT VERIFIED` and leave a useful link.
- Public repository files may be Markdown; the **student-facing generated package stays PDF-only**.
- **Primary UX:** one searchable `00_FIND_ALT_HER_<SUBJECT>_<date-version>.pdf` directly in each subject's `AI-Generated/` folder (outside the versioned run subfolder), with supporting PDF outputs in a new `AI-Generated/<run>/` subfolder. All new PDFs are under AI-Generated; leave legacy indexes in place. If no storage write, deliver download PDFs and advise manual placement.
- **Strict phase order:** inventory/analyze the explicitly shared folder including embedded images, photos, audio and video when supported → virtually organize references by subject/topic → produce supporting offline PDF summaries → **produce the primary searchable index LAST**, including every actually created PDF and verified page.
- **Optional written-exam reference:** see `templates/STAVE_OG_GRAMMATIKOPSLAG.md`. For relevant written subjects, create a **separate, passive PDF** that maps plausible typed misspellings (the exact wrong text) to source-verified correct forms, plus context-sensitive grammar choices. It must not pretend to cover all words or all errors, reproduce an entire dictionary, or imply any PDF is automatically allowed in an exam. The source of orthographic authority is Dansk Sprognævn's current Retskrivningsordbog, with rights restrictions on bulk wordlists. Use the current official exam-aids overview (latest verified document states updated February 23, 2026; check again each term).
- **Media:** index visible diagrams and pictures using a textual subject description, actual source filename and verified location. Audio/video should yield concise factual study summaries, **not a full verbatim transcript by default**. Never hallucinate watched/listened media or timestamps; mark unsupported files as not analyzed.
- Virtual organization never moves or renames source materials. Creating new files, including one new index in a subject root if allowed, does not authorize modification of original files.
- Do not modify README onboarding flow in a way that requires any particular cloud service, website or app.

## V1.4 exam-ready workflow

Consult `subjects/MATRIX_REGISTER.md` and `templates/REFERENCE_REUSE_AND_QA.md`. Reuse a matching, unchanged verified matrix after checking applicability and current official source. Preserve every selected ID in 03 with separate local-evidence and study-coverage statuses. Avoid repeated curriculum reconstruction; prioritize actual source review, new/changed inputs and unfinished high-value sources. Unknown provenance is not automatic exclusion; validate content as practice without claiming teaching evidence. Reconcile all 07 variants and missing-topic aliases in 00. Validate definitions and method conditions, and save 01 after supporting PDFs and 00 last. Report actual version, profile paths, coverage, comparable inventories and limitations.

Consult `subjects/FAGKILDEREGISTER.md` for the individual subject and level before analyzing files. It contains source routes and material discovery hints for 46 catalogue subjects/groups/projects, not 46 fully verified curricula. Use the linked version-specific profiles where applicable; otherwise research the official document. Do not equate catalogue entries with current school offerings, or stx/hhx curricula with applicable HF requirements without verification.

Before student content analysis, build a version-specific official curriculum reference matrix using `templates/SUBJECT_REFERENCE_WORKFLOW.md` and `subjects/FAGFOKUS_OG_MATERIALE.md`. The latter is a broad discovery aid, not a verified curriculum for every level. Read all applicable objectives, core content, supplementary/local requirements, exam modes and criteria. Seek subject-specific evidence (data, original texts, practical work, diagrams, code, audio); distinguish local evidence from generated study coverage; track missing topics and provide separately labelled verified supplements where possible. Do not upload student data. Validate subject-specific representations and calculations and keep the existing folder layout.

Prioritize broad source triage followed by deep review of official requirements, teacher resources and academic materials, primary evidence, student work/feedback and remaining sources. Do not equate short-file throughput with coverage. Track unreviewed high-value sources. Preserve all important sub-concepts and substantive source passages, allow the compendium to expand, and create source-grounded cross-text or method connections. Use the reusable Danish spelling seed at `subjects/dansk-a/STAVEGRUNDLAG.md` without treating it as comprehensive. Check math and other subjects by actual level and individual exam-part restrictions.

Student start/update fields are `FAG` (subject, optionally level) and `PLACERING` (authorized folder path or link); the subject need not equal the folder name. Accept legacy `MAPPE` as a folder label.

Follow `templates/EXAM_READY_WORKFLOW.md`: verify all actual exam modes and curriculum requirements before prioritizing knowledge; research lawful previous exam examples, evaluations and subject guidance without accessing restricted materials. Build task-oriented exact-text lookup with a short method and 1–3 ranked reliable source passages; separate raw matches. Preserve teacher-provided templates, distinguish actual feedback from AI suggestions, and provide basic/application/deeper explanations and verified cross-topic connections. Process in documented batches, exclude prior project-generated PDFs from original counts and evidence, preserve restart information, and test at least 10 realistic search strings (or all relevant if fewer). Do not claim full analysis for text extraction or timed usability without a real test. Larger optional spelling reference has a documented practical target, not a guarantee or licensing exception.

## Definition of done

A profile is **complete for a specific curriculum version**, not necessarily every possible cohort, only when official 2.1/4.2/4.3 (or equivalent) have been independently checked and cited, exceptions documented, and all exam components distinguished.

Update [RESEARCH_STATUS_2026-11-16.md](exam-guidelines/RESEARCH_STATUS_2026-11-16.md) or add a newer dated status document with exact completed profiles, open questions and audit trail. Do not change the status of a topic to `complete` because a folder exists.
