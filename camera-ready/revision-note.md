# AfriLang 2026 camera-ready revision note — submission 29

Updated: Mon 30 Nov 2026, 22:30 Africa/Nairobi (UTC+3).
Source rebuilt in `/workspace/afrilang/camera-ready/` from `sources/submitted.pdf` (no author LaTeX was found). Official reviews are still only the relayed WjEG / gVJo points.

## Changes made (one line per change)

- WjEG-7. In §4.4 the operator's brand name was replaced with "mobile-money"; all operator-identifying names were removed from the TeX, bibliography and compiled PDF (zero hits). §3.2 data source is now “anonymized inbound customer-care messages from an anonymized Kenyan mobile network operator”; “referred to by pseudonym” dropped.
- WjEG-6. New §7 Ethics and Data Statement (before references) uses the already-drafted paragraph: approved use, approving body withheld, no approval to name the source, structured PII masked. Nothing invented (no body name, no approval number).
- WjEG-5. CORN is cited where the ordinal head is introduced (§3.4 and Figure 1 caption) as Shi, Cao and Raschka, *Pattern Analysis and Applications* 2023, doi 10.1007/s10044-023-01181-9 (arXiv:2111.08851). The suggested “Cao, Mirjalili, Raschka” attribution is CORAL (2020), not CORN; the official CORN citation was used instead. Flag for Chris.
- WjEG-8. The 9%→76% emergency-recall jump is removed from the abstract, introduction, §4.2 and the conclusion. Table 1 still reports 0.765 (39/51). §4.2 now says an earlier labelling regime under-called emergencies and is not treated as a comparable test result. No substitute interval or 9%/76% headline was invented.
- WjEG-1. Abstract/introduction no longer claims independence from encoder choice or hyperparameters. The text now states that we did not run encoder or hyperparameter ablations. No hyperparameter table was added from `notebook.ipynb` (that notebook is a different run).
- WjEG-9. The §3.5 sentence that implied bootstrap 95% CIs is replaced with: “Confidence intervals are not reported in the result tables.” No intervals were invented.
- WjEG-1, WjEG-2, WjEG-10, gVJo-1, gVJo-2, gVJo-3. Limitations extended (briefly, honestly) to cover: no encoder or hyperparameter ablation; the joint vs single-task comparison is not data-matched; sentiment figures are validation-split estimates (no new *n* invented; a separate human-sentiment test *n* is not reported); the gold test set reports urgency only; no per-language EN/SW/Sheng breakdown; annotator/IAA details are limited.
- Format (chairs, not a reviewer point). Title-page footer, via the jmlr2e `\ps@jmlrtps` mechanism, is exactly: Proceedings of “2026 AI for African Languages Conference. PMLR 2026.”
- WjEG-3 (not changed in the text). Teacher/SLM names are left as the paper already stated them. Gemini and Groq were not added.

## Points left open, and why

- WjEG-3. Labeller identities. Chris believes the teacher was Gemini; the executed notebook does not contain Gemini (saved runs are Groq Qwen and gpt-oss). The paper was not updated. Needs Chris to name the model and version that actually wrote the silver labels, with a log.
- WjEG-4. Hyperparameters. CONFIG values exist in `notebook.ipynb`, but that run does not match the submitted system (base vs large, gold 300 vs 120, 15 vs 10 classes, random vs temporal split, AdamW vs Adam). No table was copied in. Needs Chris to confirm which system was submitted.
- gVJo-4. Code and annotation-guideline release (no raw customer text; operator names stripped). Chris’s decision; not done here.
- Figure vs text. Figure 1 (unchanged published artwork) labels “Top 8 layers: FINE-TUNED”; the text still says “approximately the top six.” Not redrawn. Needs Chris if the figure should be corrected.
- Official OpenReview reviews (full reviewer and meta-review text) are still not on disk; this note maps only the relayed WjEG / gVJo points.
- PMLR publication agreement is unsigned. The corresponding author must sign and submit the scan; not done here, and nothing was uploaded to OpenReview.

## Build

Command: `cd /workspace/afrilang/camera-ready && latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex`  
Result: success, 14 pages (letter). Content excluding references is about 11 pages (pp. 1–11, plus a short overflow on p. 12 for the end of Ethics and the Acknowledgments). References run pp. 12–14. Footer present on p. 1 only. The operator's brand name was replaced with "mobile-money", and all operator-identifying names were removed (zero hits).
