# Source recheck — 2026-12-30

Historical baseline: [`f6f21fc29af880f8f99e32a1fa3eb3ff26677c95`](https://github.com/moadjini/somali-ai-nlp-registry/tree/f6f21fc29af880f8f99e32a1fa3eb3ff26677c95). All three October CSVs remain byte-for-byte unchanged.

This is an AI-assisted metadata recheck of 59 existing rows, supplemented with 8 documented December candidates. It is not a new exhaustive search, dataset download audit, replication of evaluation results, independent human screening, or a guarantee of availability. Rechecking a provider report establishes what it says; it does not establish the reported claim independently. Fields not re-established are marked partial or qualified. Candidates are uncounted until eligibility and duplicate decisions are reviewed by both authors.

Current counts: 35 focused; 14 multilingual; 18 watchlist, including 8 candidate leads. Current access counts: Open: 15, On request or licensed: 9, Not released: 8, Not documented: 3.

## URL response checks

The [automated link check](link-report-2026-12-30.md) tested 115 distinct CSV URLs: 78 responded directly, 33 resolved through redirects, two returned HTTP 403 (T2, R2), and two returned HTTP 503 (X08, W12). The source review recovered primary alternatives for T2, R2, and X08; W12 remains unresolved. These HTTP results do not verify a dataset download, license, or resource quality.

## Requested scope and evidence levels

Each row below records the primary records examined, direct source facts, and status of this targeted check. `Verified` means the named observation is supported by the reviewed primary record or official metadata, not that every dataset was accessed or reproduced. `Partial` means at least one material source detail remains uncertain; `Unverified` means a source was not recovered. The focused CSV also has its original, stricter `verification_level` field for identity, scale, access and license.

## Somali-focused entries

### T1 — SomaliWeb v1

**Check:** Verified.

Preprint v1 (2026-05-18) abstract confirms 819,322 docs, ~303M tokens, 40.2% fewer tokens on FLORES-200 Somali devtest, and HPLT duplicate/encoding findings. HF card changelog v1.0.1 (2026-05-19), 819,322 rows, CC BY-SA 4.0; card explicitly describes Standard Somali only after no Maay identified, with detector limitation.

**Access observation:** 2026-12-30: public HF metadata/card and dataset viewer indexed; provider CC BY-SA 4.0; payload not downloaded.

**Sources:** https://arxiv.org/abs/2605.18232; https://huggingface.co/datasets/khaledyusuf44/somaliweb-v1; https://huggingface.co/datasets/khaledyusuf44/somaliweb-v1/blob/main/README.md

**Changed fields:** language_variety, access_detail, verification_note, date_last_verified, notes.

### T2 — Redsea Cultural Foundation Somali Corpus (RCF-SC)

**Check:** Verified.

Project homepage rechecked: guest header has 2,399,658 words, 1,119 documents, 53,247 headwords, 5,553,860 inflected forms. Project corpus page reports almost 7M tagged words and 1,900 indexed docs; requires credentials. Jama 2025 article supports nearly 7M tagged words. Manual confirms credential access.

**Access observation:** 2026-12-30 indexed project page explicitly states testing-phase credential requirements; public header accessible, no bulk redistribution evidenced.

**Sources:** https://www.somalicorpus.com/?func=parseTable&lang=en&op=managecorpus; https://www.somalicorpus.com/index.php?lang=en; https://www.somalicorpus.com/documents/rcf-soc-usermanual.pdf; https://www.jstor.org/stable/48836658

**Changed fields:** reported_size, access_detail, verification_note, date_last_verified.

### T3 — Somali NLP Corpus (formerly SomNLP-Corpus)

**Check:** Verified.

Author GitHub release v1.0.0 and release announcement agree on 7,913,008 docs, 826,973,689 words and 1,129,084,663 BPE tokens from 14 sources; card described as gated with two configurations. Release explicitly states 107,326 records tagged other than Somali and no human dialect/register review.

**Access observation:** 2026-12-30 official repo/releases accessible, dataset described as gated; actual login/download not exercised.

**Sources:** https://github.com/somastllc/somali-nlp-corpus/releases; https://github.com/somastllc/somali-nlp-corpus; https://www.somast.so/blog/somali-nlp-corpus-1-0-0; https://www.somast.so/datasets/somali-nlp-corpus

**Changed fields:** access_detail, verification_note, date_last_verified, notes.

### T4 — Somali Web Corpus (soWaC)

**Check:** Partial.

Project HaBiT pages and Oslo institutional resource page confirm 79,741,231 tokens / 71,871,585 words; HaBiT describes crawler, cleaning, deduplication, separate morphology deliverable and search access. LINDAT link itself not accessible in web check.

**Access observation:** 2026-12-30: HaBiT/Oslo pages indexed; direct LINDAT item inaccessible via search tool. Historical Open status retained only as prior evidence, not current entitlement.

**Sources:** https://habit-project.eu/wiki/SomaliCorpus; https://habit-project.eu/wiki/SomaliCorpusMorpho; https://www.hf.uio.no/humit/english/resources/fem-etiopiske/; https://lindat.mff.cuni.cz/repository/items/9c985eb7-1c68-4218-bef2-03811d5ab5ab

**Changed fields:** access_detail, verification_level, verification_note, date_last_verified.

### T5 — LORELEI Somali Representative Language Pack (LDC2026T03)

**Check:** Partial.

Indexed LDC catalog confirms release 2026-04-15, authors, DOI and member/nonmember licensing, Somali and English monolingual/parallel and entity annotation. Earlier LDC2018T11 catalog explicitly superseded. Direct current open shows LDC maintenance; exact counts in historical catalog not rechecked.

**Access observation:** 2026-12-30: LDC page returned explicit temporary maintenance; previous licensed distribution, current download untested.

**Sources:** https://catalog.ldc.upenn.edu/LDC2026T03; https://doi.org/10.35111/fpcm-c704; https://catalog.ldc.upenn.edu/LDC2018T11; https://catalog.ldc.upenn.edu/docs/LDC2026T03/

**Changed fields:** reported_size, access_detail, verification_level, verification_note, date_last_verified.

**Interpretation:** LDC licensed distribution under membership/nonmember terms; current catalog temporarily unavailable on 2026-12-30 check. Official indexed LDC2026T03 catalog Data section and DOI 10.35111/fpcm-c704 support sizes and access agreement; direct catalog showed a maintenance notice at recheck. No data downloaded.

### T6 — Somali Web Corpus V1

**Check:** Verified.

Provider card/viewer lists MIT metadata, 217,528 rows, 1.35 GB, JSONL cleaned paragraphs, source list BBC Somali, Shabeele, SONNA and others. SomGPT card explicitly references this upstream dataset.

**Access observation:** 2026-12-30 public HF card and viewer indexed, MIT provider label; data payload not downloaded.

**Sources:** https://huggingface.co/datasets/maanka2/somali-web-corpus; https://huggingface.co/maanka2/somgpt

**Changed fields:** access_detail, license_terms, verification_note, date_last_verified.

### L1 — SomBERTa

**Check:** Partial.

2025 preprint abstract confirms average 87.99%; author Github README expressly states official model/resource release and links model; redirected canonical HF model page shows public safetensors, 0.1B parameters, no model card or license displayed. GitHub states raw social-media fake-news and toxicity data omitted for privacy/ethics and can be requested separately. GitHub folder listing shows code/data but individual dataset files not verified.

**Access observation:** 2026-12-30 author Github accessible and explicitly links model; public HF metadata shows safetensors and 0.1B parameters. Raw social media datasets require request. No weights downloaded.

**Sources:** https://arxiv.org/abs/2503.18117; https://github.com/shuakshay/FNaTCwSomBERTa; https://huggingface.co/shuabdaud/SomBERTa

**Changed fields:** resource_url, evidence_type, access_status, access_detail, license_terms, license_basis, verification_level, verification_note, date_last_verified, notes.

**Interpretation:** Public model repository linked by authors; license not displayed. GitHub code/data folders listed; raw fake-news and toxicity data withheld and request-only per author README. Preprint abstract, official GitHub README, canonical HF model metadata verified; model/data payload not downloaded and GitHub file-level contents not audited.

### L2 — SomGPT

**Check:** Verified.

Current provider card explicitly confirms Gemma 3 270M architecture, base rather than instruction-tuned, training corpus T6 and Gemma license; metadata lists BF16 safetensors 0.3B rounded, no evaluation in card; no hosted inference provider.

**Access observation:** 2026-12-30 public HF model page and metadata, Gemma provider license; no weight download.

**Sources:** https://huggingface.co/maanka2/somgpt; https://huggingface.co/datasets/maanka2/somali-web-corpus

**Changed fields:** access_detail, verification_note, date_last_verified.

### G1 — Somali lemmatization lexicon and lemmatizer

**Check:** Partial.

ACL 2026 article abstract explicitly confirms >5,584 roots and 78,629 derived POS-tagged forms, 294 docs and 51.27/44.14/59.51 accuracies. 2023 author preprint abstract confirms 1,247 roots, 7,173 derived forms, 120 docs, 57/60.57/95.87% results. SAIL direct resources page inaccessible; downloadable lexicon and license not independently verified.

**Access observation:** 2026-12-30 ACL and arXiv records public; asset availability unknown.

**Sources:** https://aclanthology.org/2026.africanlp-main.17/; https://arxiv.org/abs/2308.01785; https://www.sail.just.edu.so/resources

**Changed fields:** access_detail, verification_level, verification_note, date_last_verified.

### E1 — SomaliBench v0 (SomaliBench Eval)

**Check:** Verified.

Preprint v2 revised 2026-08-13: 100 paired English/Somali probes; four models, refusal gaps 0.40–0.93, 34 judge-declined response classifications manually labeled, 74 comparable spot-checks; raw generations withheld. HF metadata indicates 200 rows and CC BY-NC 4.0. Gaps are response-classification results, not harmful compliance rates.

**Access observation:** 2026-12-30 public HF prompt card and CC BY-NC 4.0 metadata; raw generations not released. No dataset downloaded.

**Sources:** https://arxiv.org/abs/2605.25420v2; https://huggingface.co/datasets/khaledyusuf44/somalibench-v0

**Changed fields:** reported_size, annotation, access_detail, verification_note, date_last_verified, notes.

### S1 — 40 years later: automatic transcription of Somali

**Check:** Verified.

Roma Tre scanned author chapter pp.122–125,128: Somali-Somali variant spoken in Djibouti; WARGEYS almost 3M words; HAATUF one-hour test; Table 2 p.125 WER 28.3% none, 21.5% hypothesis/test spelling standardized, 20.2% WARGEYS training plus HAATUF test standardized; conclusion p.128 RTD WER 62.1%. RTD extract manually transcribed; ASAAS acoustic corpus transcribed, duration not given in located method.

**Access observation:** 2026-12-30: Open paper, no released study corpus or checkpoint located.

**Sources:** https://arcadia.sba.uniroma3.it/handle/2307/5694; https://arcadia.sba.uniroma3.it/bitstream/2307/5694/1/40%20years%20later_Automatic%20transcription%20of%20Somali_Nimaan%20Abdillahi%20Kaourah.pdf

**Changed fields:** reported_size, reported_results, additional_urls, verification_note, date_last_verified, notes.

### S2 — Automatic speech recognition for humanitarian applications in Somali

**Check:** Verified.

ISCA paper abstract and §3 p.2: target train 1.57h annotated Somali radio phone-ins; test 10 min. Multilingual external acoustic training also employed. Best CNN-TDNN-BLSTM WER 53.75%.

**Access observation:** 2026-12-30: Paper available; no study data release located.

**Sources:** https://www.isca-archive.org/sltu_2018/menon18_sltu.pdf; https://arxiv.org/abs/1807.08669; https://www.unglobalpulse.org/document/automatic-speech-recognition-for-humanitarian-applications-in-somali/

**Changed fields:** reported_size, additional_urls, verification_note, date_last_verified.

### S3 — Improved low-resource Somali speech recognition by semi-supervised acoustic and language model training

**Check:** Verified.

ISCA article abstract, Tables 5–6 and §7: 1.57h manually annotated in-domain radio speech and 17.55h untranscribed pool; best ASR3 acoustic configuration WER 50.95% and best combined language modeling WER 49.59%, compared with previous 53.75%.

**Access observation:** 2026-12-30: Paper available; no released study data or weights located.

**Sources:** https://www.isca-archive.org/interspeech_2019/biswas19_interspeech.html; https://www.isca-archive.org/interspeech_2019/biswas19_interspeech.pdf; https://arxiv.org/abs/1907.03064

**Changed fields:** resource_name, reported_results, additional_urls, verification_note, date_last_verified.

### S4 — MATERIAL Somali-English Language Pack (LDC2024S10)

**Check:** Partial.

LDC catalog confirms ~80h conversational calls, ~10% transcription and ~4% translation, Northern and Benaadir dialect regions, age 16–60, approximate gender balance, licensed web download. Catalog describes development by Appen for IARPA MATERIAL.

**Access observation:** 2026-12-30: LDC licensed web download listing active; no data retrieved.

**Sources:** https://catalog.ldc.upenn.edu/LDC2024S10; https://catalog.ldc.upenn.edu/license/material-somali-english-agreement-non-member.pdf

**Changed fields:** reported_size, additional_urls, access_detail, verification_level, verification_note, date_last_verified, notes.

**Interpretation:** Licensed web download through LDC, subject to applicable member/non-member or for-profit LDC agreement Official LDC2024S10 catalog lists ~80h calls, ~10% transcripts and ~4% English translations, Northern and Benaadir varieties; licensed distribution. Direct catalog maintenance occurred during earlier check; details verified in indexed official catalog.

### S5 — DDD Somali ASR Speech Dataset (68 hours), Parts 1–3, Research

**Check:** Verified.

All three official MDC listings describe parts of one 68h collection, datasheet approximate 70h total; Part 1 page gives 7.68 GB and Request Access. Datasheet names maxaatirii dialect. CC BY 4.0 label plus additional research-only, no redistribution/re-hosting without permission, no identification/cloning/biometrics/surveillance restrictions. Provider HF 68H card also gated but relation to MDC parts not documented.

**Access observation:** 2026-12-30: All three collection listings public, request-access for research release; HF 68H card publicly visible but access requires agreeing to conditions.

**Sources:** https://mozilladatacollective.com/datasets/cmmng8btl000yl807k8qtx891; https://mozilladatacollective.com/datasets/cmmnixx2d0043ml07zbq1i7oi; https://mozilladatacollective.com/datasets/cmmniydvi0047ml07nt6z5xud; https://huggingface.co/datasets/Digital-Divide-Data/Somali-ASR-Subset-68H

**Changed fields:** resource_name, language_variety, reported_size, additional_urls, access_status, access_detail, verification_note, date_last_verified, notes.

**Interpretation:** Request access through Mozilla Data Collective; research/non-commercial use and additional terms; commercial release separately arranged by provider All three official MDC listings describe parts of one 68h collection, datasheet approximate 70h total; Part 1 page gives 7.68 GB and Request Access. Datasheet names maxaatirii dialect. CC BY 4.0 label plus additional research-only, no redistribution/re-hosting without permission, no identification/cloning/biometrics/surveillance restrictions. Provider HF 68H card also gated but relation to MDC parts not documented.

### S6 — Ogaal ASR

**Check:** Verified.

Provider model card Published Somali results and Training overview: 72.1h; 39,604 train/429 validation/428 test rows; ~5k curated prompts and 19 speakers; test WER .2278/CER .1186, validation .2166/.1054; Apache-2.0 in card and metadata; training collection private.

**Access observation:** 2026-12-30: Public model files listed, Apache-2.0; private training data not available.

**Sources:** https://huggingface.co/Ogaal-Labs/Ogaal-ASR; https://github.com/Ogaal-Labs/Ogaal-ASR; https://huggingface.co/Ogaal-Labs/Ogaal-ASR/blob/main/MODEL_SCOPE.md

**Changed fields:** reported_size, reported_results, verification_note, date_last_verified.

### S7 — AfriVoices-KE (Somali portion)

**Check:** Verified.

ACL paper Table 1 p.295 118 scripted +384 unscripted=502h, 633 contributors; p.294 100% unscripted Somali transcription and Maxatiri dialect; §7 p.296 CC BY 4.0 and request form. HF card currently gated with no dataset card, no independent license displayed; prose >90% conflicts with Table 1 (~76.5%).

**Access observation:** 2026-12-30: Gated on HF; access conditions require sign-in, not accepted. Paper specifies request form.

**Sources:** https://aclanthology.org/2026.sigul-1.29/; https://aclanthology.org/2026.sigul-1.29.pdf; https://huggingface.co/datasets/Anv-ke/Somali

**Changed fields:** access_detail, verification_note, date_last_verified, notes.

### S8 — BuzzASR Somali model

**Check:** Verified.

Official ACL Findings record now available; provider model card FLEURS CER 18.24%, WER 50.96%, zero-shot CER 34.49%; Common Voice row placeholder -100.0/None; MIT metadata, full Whisper-large-v3 fine-tuning with native per-language tokenizer plus text multitask training; FLEURS and Common Voice 25.0 audio; Goldfish text.

**Access observation:** 2026-12-30: Public model files listed, MIT.

**Sources:** https://aclanthology.org/2026.findings-emnlp.2335/; https://huggingface.co/BuzzASR/somali; https://arxiv.org/abs/2609.09554

**Changed fields:** reported_size, source_url, additional_urls, evidence_type, verification_note, date_last_verified, notes.

### S9 — Somali (Somalia) conversational telephony (SOM_ASR001)

**Check:** Verified.

Appen catalog current page SOM_ASR001 confirms 50.5h, collected Somalia 2011, fully transcribed/time-stamped, pronunciation lexicon, 99% mobile/1% landline, 8 kHz stereo a-law, general domain (read speech/digits/names/commands). Commercial catalog; terms not published.

**Access observation:** 2026-12-30: Commercial catalog listing available; exact licensing terms/access unverified without quote.

**Sources:** https://www.appen.com/data-catalog/audio-catalogue/som-asr001

**Changed fields:** verification_note, date_last_verified.

### S10 — Thiomi dataset (Somali speech; public 5k subset and full-corpus study)

**Check:** Partial.

Author paper Table 5 Somali 97,537 recordings (hours unspecified); §6.2 all collected audio transcribed; Table 7 Somali WER 4.3% undefined WER(CV) setup; §8.2 CC BY 4.0 for dataset. Author-linked public thiomi-5k card lists som_Latn subset 5,453 train +1,365 test samples (8.69+2.17=10.86h), separate from full corpus; no license in subset card/metadata found.

**Access observation:** 2026-12-30: Public ungated thiomi-5k dataset listing and viewer; full corpus and ASR model release not located; subset license not stated in card.

**Sources:** https://arxiv.org/html/2603.29244v1; https://huggingface.co/datasets/thiomi/thiomi-5k; https://huggingface.co/datasets/thiomi/thiomi-5k/blob/main/README.md

**Changed fields:** resource_name, reported_size, reported_results, annotation, resource_url, additional_urls, access_status, access_detail, license_terms, verification_level, verification_note, date_last_verified, notes.

**Interpretation:** Public thiomi-5k Somali speech subset; access category applies only to subset. Full 97,537-recording corpus and evaluated ASR model release not verified. Author paper Table 5 Somali 97,537 recordings (hours unspecified); §6.2 all collected audio transcribed; Table 7 Somali WER 4.3% undefined WER(CV) setup; §8.2 CC BY 4.0 for dataset. Author-linked public thiomi-5k card lists som_Latn subset 5,453 train +1,365 test samples (8.69+2.17=10.86h), separate from full corpus; no license in subset card/metadata found.

### S11 — Somali STT Corpus (Somast)

**Check:** Verified.

Provider corpus page directly confirms 67.2h, 35,810 clips, 39 speakers, 14,270 prompts, 29 topics, sentence transcripts, WAV 48 kHz mono + CSV; Unreleased, license not decided yet; label Somali (af) inconsistent with language. Current homepage/blog describes 67.2h trained whisper-som-small preview, no evidence of actual checkpoint release from these pages.

**Access observation:** 2026-12-30: Provider page explicitly unreleased and license undecided.

**Sources:** https://www.somast.so/datasets/somali-stt-corpus; https://www.somast.so/blog/whisper-som-small; https://www.somast.so/

**Changed fields:** source_url, additional_urls, verification_note, date_last_verified, notes.

### P1 — MMS Somali text-to-speech (facebook/mms-tts-som)

**Check:** Verified.

Official model card Somali VITS checkpoint, metadata 36.3M parameters and CC BY-NC 4.0; no Somali-specific evaluation reported in model card checked.

**Access observation:** 2026-12-30: Public model files listed; non-commercial license.

**Sources:** https://huggingface.co/facebook/mms-tts-som; https://jmlr.org/papers/v25/23-1318.html

**Changed fields:** verification_note, date_last_verified.

### P2 — Thiomi dataset (Somali TTS baseline)

**Check:** Verified.

Author paper §7.3/Table 9: VITS ~30M parameters; Somali MOS 3.76, naturalness 3.82, intelligibility 3.70; 5 independent native-speaker evaluators, 50 synthesized utterances per language. §7.4/Table 10 and conclusion model release planned; Thiomi 5k dataset is not evaluated model.

**Access observation:** 2026-12-30: No matching TTS model release located; dataset subset public.

**Sources:** https://arxiv.org/html/2603.29244v1; https://huggingface.co/datasets/thiomi/thiomi-5k

**Changed fields:** additional_urls, access_detail, verification_note, date_last_verified, notes.

### M1 — English-Somali parallel corpus (clean, 8k pairs)

**Check:** Verified.

Dataset Details and metadata: 8,912 rows, 661 kB, one train split, CC BY 4.0. Preview includes short phrases and single words; translation provenance not specified.

**Access observation:** 2026-12-30: public dataset card and train preview visible; file download not attempted.

**Sources:** https://huggingface.co/datasets/tufaax/en-so-parallel-clean-8k

**Changed fields:** verification_note, date_last_verified, notes.

### M2 — Thiomi Somali–English translation (public subset and full-corpus study)

**Check:** Partial.

Preprint Table 8 confirms Somali-English training 60,002 pairs and BLEU 64.2/53.2 in respective directions; §8.2 indicates CC BY 4.0. Authors' thiomi-5k card has Somali 5,453 train and 1,365 test rows, 8.69+2.17 hours; this is a subset, not proof of the entire research corpus being publicly accessible.

**Access observation:** 2026-12-30: public subset card visible; full data/model access unconfirmed.

**Sources:** https://arxiv.org/html/2603.29244v1; https://huggingface.co/datasets/thiomi/thiomi-5k

**Changed fields:** resource_name, reported_size, resource_url, access_status, access_detail, license_terms, verification_level, verification_note, date_last_verified, notes.

**Interpretation:** Public thiomi-5k aligned Somali subset; full 60,002-pair training corpus and NLLB fine-tune release not verified. Access category applies only to public subset. Preprint §§7.2, 8.2 and public subset card checked. Full training corpus and trained model availability unresolved.

### M3 — Low-resource machine translation training curriculum fit for low-resource languages

**Check:** Verified.

2021 v2 preprint abstract reports 29.3 BLEU for supervised Somali→English MT. Springer chapter citation explicitly uses 2024, pp. 453–458, first online 10 November 2023, DOI 10.1007/978-981-99-7025-4_39; chapter full text not inspected.

**Access observation:** 2026-12-30: Springer abstract view available; chapter behind subscription; preprint abstract open.

**Sources:** https://arxiv.org/abs/2103.13272; https://link.springer.com/chapter/10.1007/978-981-99-7025-4_39

**Changed fields:** creator, year, reported_results, source_url, additional_urls, verification_note, date_last_verified, paper_citation, notes.

### M4 — Somali STEM terminology dataset

**Check:** Verified.

Overview, Distribution and License: 100 public rows, 20 per domain; provider asserts 3,000+ full terms; public sample CC BY 4.0, separately licensed full dataset upon request.

**Access observation:** 2026-12-30: public sample viewer accessible; full dataset request/licensing only.

**Sources:** https://huggingface.co/datasets/planwise-data/somali-stem-dataset

**Changed fields:** reported_size, verification_note, date_last_verified.

### M5 — Benchmarking neural and statistical machine translation on low-resource African languages

**Check:** Partial.

Tables 1 and 3 confirm 24.8k pairs/758k words and 354k augmented pairs, baseline 15.1/14.4 SMT/NMT and augmented 17.3/25.0 on text. Model/recipe pages were not accessible through current check; October observations stand as historical.

**Access observation:** 2026-12-30: paper open; model and recipe URLs failed web-tool access; current availability unknown.

**Sources:** https://aclanthology.org/2020.lrec-1.325.pdf#page=2; https://aclanthology.org/2020.lrec-1.325.pdf#page=4; https://www.cs.jhu.edu/~kevinduh/a/sockeye-recipes-models/egs/iarpa-material/so-en/; https://github.com/kevinduh/sockeye-recipes/tree/master/egs/iarpa-material

**Changed fields:** access_detail, verification_level, verification_note, date_last_verified.

### C1 — Comparative analysis of ML and DL models for sentiment analysis in Somali

**Check:** Verified.

Publisher abstract reports decision tree 87.94% and LSTM 88.58%, describes CC100 as 78M texts; no independently established number of labeled samples or label provenance in abstract.

**Access observation:** 2026-12-30: publisher page and abstract accessible; no linked labeled dataset identified.

**Sources:** https://www.internationaljournalssrg.org/IJEEE/paper-details?Id=522; https://repository.simad.edu.so/id/eprint/347/1/IJEEE-V10I7P104.pdf

**Changed fields:** access_detail, verification_note, date_last_verified, notes.

### C2 — Somali Twitter hate speech detection dataset (2019-2025)

**Check:** Partial.

Institute page dated 2025-10-31 reports 7,219 tweets collected by scraping/API; institute listing reports JSON, 1.2GB, but no files, annotation scheme, explicit data license or access route documented.

**Access observation:** 2026-12-30: public description and catalogue visible; dataset download/request procedure not documented.

**Sources:** https://ai.simad.edu.so/somali-twitter-hate-speech-detection-dataset-2019-2025/; https://ai.simad.edu.so/datasets/

**Changed fields:** reported_size, verification_note, date_last_verified, notes.

### C3 — SomBERTa fake-news and toxicity datasets

**Check:** Partial.

Authors' official README explicitly withholds raw social media fake news and toxicity datasets for privacy/ethics, and gives research request/application process; public repo contains other resources and links model. Gedi reports Maay coverage caveat.

**Access observation:** 2026-12-30: public repository visible; specific raw datasets request-only; no request submitted.

**Sources:** https://arxiv.org/abs/2503.18117; https://github.com/shuakshay/FNaTCwSomBERTa; https://link.springer.com/article/10.1007/s44248-026-00109-y

**Changed fields:** resource_url, access_status, access_detail, license_terms, verification_level, verification_note, date_last_verified, notes.

**Interpretation:** Raw fake-news/toxicity data are withheld from public repo; authors describe application forms for research access upon contact. Public model and code are distinct artifacts. Original paper and official repository README checked; raw social-media datasets not in public repository; application route documented.

### D1 — Automatic identification of Maxaatiri and Maay Somali dialects from speech

**Check:** Partial.

Author preprint abstract mirrored on ResearchGate confirms 180 balanced segments and held-out 81.48% accuracy, 81.43% weighted F1; broadcast sources restricted, speaker-level metadata absent, results preliminary. Direct publisher DOI not accessible via tool.

**Access observation:** 2026-12-30: author preprint mirror visible; direct Research Square link inaccessible; no raw release located.

**Sources:** https://doi.org/10.21203/rs.3.rs-10071456/v1; https://www.researchgate.net/publication/408433007_Automatic_Identification_of_Maxaatiri_and_Maay_Somali_Dialects_from_Speech_Using_Mel-Spectrogram-Based_Convolutional_Neural_Networks

**Changed fields:** verification_level, verification_note, date_last_verified, notes.

### D2 — Somali dialect identification in low-resource settings

**Check:** Verified.

§§3.1–3.2 dataset construction and validation; Fig.9 shows 99.05% NB, 98.55% SVM on initial stratified split; authors additionally report cross-validation and source-aware/duplicate controls; data availability statement reasonable request.

**Access observation:** 2026-12-30: publisher article accessible, dataset available on reasonable request according to paper; no data request attempted.

**Sources:** https://link.springer.com/article/10.1007/s44248-026-00109-y

**Changed fields:** reported_results, verification_note, date_last_verified.

### R1 — Somali information retrieval corpus

**Check:** Verified.

§3.5 and Table 3: 2,335 documents, 16 relevance queries, P@10 PRF 0.687 vs baseline 0.512. Conclusion describes corpus as publicly available but no specific data link located.

**Access observation:** 2026-12-30: paper available on ACL Anthology; direct corpus download unknown.

**Sources:** https://aclanthology.org/2023.emnlp-main.462.pdf

**Changed fields:** access_detail, verification_note, date_last_verified.

### R2 — CIRAL (Somali portion)

**Check:** Verified.

Table 4 of SIGIR paper confirms 827,552 passages from 629,441 articles and 348 queries (10+99+239); passage card lists Apache-2.0. Query and relevance judgments hosted separately. Passage card now shows dataset viewer error because custom dataset scripts are no longer supported.

**Access observation:** 2026-12-30: public cards visible, corpus viewer error; no files downloaded.

**Sources:** https://cs.uwaterloo.ca/~jimmylin/publications/Adeyemi_etal_SIGIR2024.pdf#page=6; https://huggingface.co/datasets/CIRAL/ciral-corpus; https://huggingface.co/datasets/CIRAL/ciral; https://github.com/ciralproject/ciral

**Changed fields:** additional_urls, access_detail, verification_note, date_last_verified.

## Multilingual entries

### X01 — CC-100 and XLM-R

**Check:** Verified.

XLM-R Appendix A Table 6 (PDF page 11) reports Somali 62 million tokens and 0.4 GiB. HF card says its CC-100 is an attempt to recreate training data, license unknown, viewer script unsupported.

**Access observation:** 2026-12-30 HF card publicly visible; viewer unavailable, download not tested.

**Sources:** https://aclanthology.org/2020.acl-main.747.pdf; https://huggingface.co/datasets/statmt/cc100

**Changed fields:** date_last_verified, notes.

### X02 — AfriBERTa

**Check:** Verified.

Original paper reports 11 African languages; author's HF card lists Somali configuration and train/test splits (lines 125–167); corpus uses BBC News and Common Crawl; model links present.

**Access observation:** 2026-12-30 card and project visible, HF viewer error, actual download not tested.

**Sources:** https://aclanthology.org/2021.mrl-1.11/; https://huggingface.co/datasets/castorini/afriberta-corpus; https://github.com/keleog/afriberta

**Changed fields:** date_last_verified, notes.

### X03 — AfroXLMR

**Check:** Verified.

Author model card explicitly includes Somali among 17 African languages, plus Arabic, French and English; MIT label.

**Access observation:** 2026-12-30 public model card and weights listing; download not tested.

**Sources:** https://aclanthology.org/2022.coling-1.382/; https://huggingface.co/Davlan/afro-xlmr-large

**Changed fields:** somali_component, date_last_verified, notes.

### X04 — NLLB-200

**Check:** Verified.

Official NLLB model card available and states CC BY-NC 4.0; FLORES language list gives Somali som_Latn as evaluation language for NLLB project.

**Access observation:** 2026-12-30 public model card and files listing; weights not downloaded.

**Sources:** https://doi.org/10.1038/s41586-024-07335-x; https://huggingface.co/facebook/nllb-200-distilled-600M; https://github.com/facebookresearch/flores/blob/main/flores200/README.md

**Changed fields:** somali_component, resource_url, date_last_verified, notes.

### X05 — FLORES-200

**Check:** Verified.

Meta archived README identifies som_Latn and 3001 sentences in dev/devtest/hidden test; SIB-200 paper Section 2.1 specifies 997 dev, 1012 devtest, 992 hidden test, originally translated sentences.

**Access observation:** 2026-12-30 publicly readable archived original repo with download link; dataset download not tested.

**Sources:** https://github.com/facebookresearch/flores/blob/main/flores200/README.md; https://aclanthology.org/2024.eacl-long.14.pdf

**Changed fields:** somali_component, resource_url, date_last_verified, notes.

### X06 — XL-Sum

**Check:** Verified.

Authors' README data table Somali 5,962 train, 745 dev, 745 test, total 7,452 (line 257); original data source BBC Somali. License section (335–337) CC BY-NC-SA 4.0 for non-commercial research, underlying copyrights remain with owners.

**Access observation:** 2026-12-30 official repository and download link listed, not tested.

**Sources:** https://github.com/csebuetnlp/xl-sum; https://huggingface.co/datasets/csebuetnlp/xlsum

**Changed fields:** date_last_verified, notes.

### X07 — Belebele

**Check:** Verified.

Official HF card reports 900 questions per language variant, Somali som_Latn, test-only evaluation; official GitHub README says benchmark CC BY-SA 4.0 and its separate training set is differently licensed.

**Access observation:** 2026-12-30 official cards/repo public; no data download tested.

**Sources:** https://huggingface.co/datasets/facebook/belebele; https://github.com/facebookresearch/belebele

**Changed fields:** somali_component, date_last_verified, notes.

### X08 — SIB-200

**Check:** Verified.

Paper Table 1 lists parallel dataset 701 train/99 dev/204 test=1,004, seven topic classes; HF README config som_Latn explicitly points to corresponding TSV files. HF license CC BY-SA 4.0.

**Access observation:** 2026-12-30 public repository card and viewer visible; no files downloaded.

**Sources:** https://aclanthology.org/2024.eacl-long.14.pdf; https://huggingface.co/datasets/Davlan/sib200/blob/main/README.md; https://huggingface.co/datasets/Davlan/sib200

**Changed fields:** date_last_verified, notes.

### X09 — MasakhaNEWS

**Check:** Verified.

Author repo lines 208–229 explicitly reports Somali 1,021 train/148 validation/294 test=1,463. HF card label AFL 3.0.

**Access observation:** 2026-12-30 public dataset card and repo visible; download not tested.

**Sources:** https://github.com/masakhane-io/masakhane-news; https://huggingface.co/datasets/masakhane/masakhanews

**Changed fields:** date_last_verified, notes.

### X10 — AfriHate

**Check:** Verified.

Published paper Table 5, PDF page 5, Somali column: 388 hate (8.3%), 1,404 abusive (30.1%), 2,868 neutral (61.6%), total 4,660. HF card has som configuration with train/dev/test and Apache 2.0 label.

**Access observation:** 2026-12-30 public card and split listing visible; no data download tested.

**Sources:** https://aclanthology.org/2025.naacl-long.92.pdf#page=5; https://huggingface.co/datasets/afrihate/afrihate/blob/main/README.md

**Changed fields:** resource_url, date_last_verified, notes.

### X11 — Emotion perception across 15 African languages

**Check:** Verified.

Paper §3.1 (page 2) explicitly includes Somali among 15 languages and reuses pre-existing datasets, using social-media and news-headline text; paper analyzes length, sentiment, co-occurrence and intensity. Exact independent Somali corpus release is not established.

**Access observation:** 2026-12-30 paper public; underlying dataset access/individual Somali sample count unknown.

**Sources:** https://arxiv.org/abs/2503.19642; https://arxiv.org/pdf/2503.19642

**Changed fields:** date_last_verified, notes.

### X12 — FLEURS

**Check:** Verified.

Official README metadata config so_so starts at line 13279; lines 13422–13433 give 3,149 train, 432 validation, 1,019 test, total 4,600 recordings. Read speech based on FLORES sentences.

**Access observation:** 2026-12-30 official dataset card and metadata public; audio download not tested.

**Sources:** https://huggingface.co/datasets/google/fleurs/blob/main/README.md; https://huggingface.co/datasets/google/fleurs

**Changed fields:** date_last_verified, notes.

### X13 — Whisper

**Check:** Verified.

OpenAI tokenizer.py includes so=Somali. BuzzASR official author card reports zero-shot Whisper-large-v3 CER 34.49% on FLEURS; Common Voice not evaluated for Somali. This is a later third-party experimental comparison, not original Whisper paper result.

**Access observation:** 2026-12-30 official Whisper source and BuzzASR model card public; weights not downloaded.

**Sources:** https://github.com/openai/whisper; https://github.com/openai/whisper/blob/main/whisper/tokenizer.py; https://huggingface.co/BuzzASR/somali; https://arxiv.org/html/2609.09554v2

**Changed fields:** date_last_verified, notes.

### X14 — MMS

**Check:** Verified.

MMS ASR card documents 1,162-language checkpoint including som; LID-126 supported-languages list includes som; Somali TTS checkpoint also exists. ASR and LID cards state CC BY-NC 4.0.

**Access observation:** 2026-12-30 public model cards, file listings; weights not downloaded.

**Sources:** https://jmlr.org/papers/v25/23-1318.html; https://huggingface.co/facebook/mms-1b-all; https://huggingface.co/facebook/mms-lid-126; https://huggingface.co/facebook/mms-tts-som

**Changed fields:** somali_component, resource_url, date_last_verified, notes.

## Prior watchlist entries

### W03 — SomNLP-Translate

**Check:** Verified.

Current Somast repository README Status and milestone table: M1 foundation complete, M2 data downloading through M6 publication planned; example JSON is a schema illustration, not a released corpus.

**Access observation:** Public repository documentation accessible on 2026-12-30; dataset itself not confirmed released.

**Sources:** https://github.com/somastllc/SomNLP-Translate; https://github.com/goobolabs/SomNLP-Translate

**Changed fields:** source_url, reason_not_counted, last_checked, notes.

### W04 — SAIL resource hub listings

**Check:** Partial.

Current indexed primary resource hub names pretraining, fine-tuning, lemmatization, multimodal QA, MT, news classification, SomT5, SomBERTa/b and lexical database; descriptions remain generic. Direct open of /resources failed; current homepage confirms existing lemmatization and fake-news research.

**Access observation:** Homepage accessible; indexed hub recovered but current direct retrieval failed, and target downloads not verified.

**Sources:** https://www.sail.just.edu.so/resources; https://www.sail.just.edu.so/

**Changed fields:** reason_not_counted, last_checked, notes.

### W05 — Somali NLP Engine (SAIL)

**Check:** Partial.

Old CMS link unavailable to web retrieval. Current official homepage names Somali NLP Engine (Foundational Text AI), but does not provide actual corpus, architecture, evaluation or toolkit release.

**Access observation:** Current homepage accessible; old CMS link not accessible to retrieval; toolkit/API availability unknown.

**Sources:** https://cms.sail.just.edu.so/?p=20; https://www.sail.just.edu.so/

**Changed fields:** reason_not_counted, last_checked, notes.

### W06 — Somali Machine Translation System (SAIL)

**Check:** Unverified.

Old individual CMS page for Somali Machine Translation System could not be retrieved. Current SAIL official homepage provides general research descriptions and projects, but no verified new artifact-specific evidence for this exact named system.

**Access observation:** Unknown; current official site is available, but original system page not retrievable.

**Sources:** https://cms.sail.just.edu.so/?p=27; https://www.sail.just.edu.so/projects; https://www.sail.just.edu.so/

**Changed fields:** reason_not_counted, last_checked.

### W07 — Somali OCR System (SAIL)

**Check:** Unverified.

Old individual CMS page for Somali OCR System could not be retrieved. Current SAIL official homepage provides general research descriptions and projects, but no verified new artifact-specific evidence for this exact named system.

**Access observation:** Unknown; current official site is available, but original system page not retrievable.

**Sources:** https://cms.sail.just.edu.so/?p=31; https://www.sail.just.edu.so/projects; https://www.sail.just.edu.so/

**Changed fields:** reason_not_counted, last_checked.

### W08 — Somali Text-to-Speech Engine (SAIL)

**Check:** Unverified.

Old individual CMS page for Somali Text-to-Speech Engine could not be retrieved. Current SAIL official homepage provides general research descriptions and projects, but no verified new artifact-specific evidence for this exact named system.

**Access observation:** Unknown; current official site is available, but original system page not retrievable.

**Sources:** https://cms.sail.just.edu.so/?p=24; https://www.sail.just.edu.so/projects; https://www.sail.just.edu.so/

**Changed fields:** reason_not_counted, last_checked.

### W09 — Somali AI Chatbot Platform (SAIL)

**Check:** Unverified.

Old individual CMS page for Somali AI Chatbot Platform could not be retrieved. Current SAIL official homepage provides general research descriptions and projects, but no verified new artifact-specific evidence for this exact named system.

**Access observation:** Unknown; current official site is available, but original system page not retrievable.

**Sources:** https://cms.sail.just.edu.so/?p=22; https://www.sail.just.edu.so/projects; https://www.sail.just.edu.so/

**Changed fields:** reason_not_counted, last_checked.

### W10 — COVID-19 Somali WhatsApp chatbot

**Check:** Verified.

UNDP Somalia Accelerator Lab story dated 27 Apr 2020, sections What does the chatbot do and How is it different: human contributors (medical professionals, activists, translators) curated local FAQs; audio voice-over and text/voice inputs; creator reported roughly 3,000 messages and nearly 1,000 users. No actual NLP implementation, evaluation or data release described.

**Access observation:** Article accessible on 2026-12-30; current operation of 2020 service unknown (not tested).

**Sources:** https://somalia.un.org/en/45581-new-somali-whatsapp-chatbot-helps-fight-against-covid-19

**Changed fields:** source_url, reason_not_counted, last_checked, notes.

### W11 — Somast Whisper-based ASR model

**Check:** Verified.

Provider blog dated May 27 2026, updated Oct 20, describes Whisper-small 244M fine-tuning on 67.2 hours/35,810 clips/39 speakers (Somali STT Corpus), 8,000 steps, 11.4% WER versus 18.4% zero-shot on held-out radio speech. The current homepage/mentorship calls it ASR preview/internal preview despite blog public-release claim. No model card at guessed Goobo/Somast URLs was retrievable.

**Access observation:** Provider blog and research abstract accessible 2026-12-30; direct checkpoint availability and license unverified.

**Sources:** https://www.somast.so/blog/whisper-som-small; https://www.somast.so/research/low-resource-asr-for-somali-corpus-design-and-whisper-fine-tuning; https://www.somast.so/en/models; https://www.somast.so/mentorship

**Changed fields:** source_url, reason_not_counted, last_checked, notes.

### W12 — Somali Political-Text Analysis (JUST student project)

**Check:** Unverified.

Original public student-project domain not accessible via web retrieval; exact title searches surfaced no primary record. SAIL publications on fake news do not establish the student project identity.

**Access observation:** Unknown; original site failed retrieval.

**Sources:** https://somalimisinfodetection.duckdns.org/; https://www.sail.just.edu.so/

**Changed fields:** reason_not_counted, last_checked.

## New candidate watchlist entries

### W13 — Qor Af-Soomaali — Unkad Somali Corpus v0.4.0

Provider dataset card This release and consent/credit: 3,629 sentences, 63,960 words, 489 documents, nine sectors, monolingual Somali; authored voluntarily, two reviewer validations and linguist signoff, metadata on contributor variety. English pairs not yet released. Count frequency derivative with this corpus, not as additional resource.

Release context: 2026-09-20 v0.4.0; discovery December, pre-cutoff published; keep October snapshot intact.

Access: Public dataset card and files; Open

License: CC BY-SA 4.0 (provider-stated)

Eligibility: candidate, not included in counts. Strong original community corpus with detailed provenance; distinct from crawled corpora and SomaliBench.

Sources: https://huggingface.co/datasets/unkadlabs/qor-af-soomaali; https://github.com/Unkadlabs/qor-af-soomaali; https://www.unkad.com/platform

### W14 — Maay ↔ Maxaa Somali Parallel Translation Corpus v0.1.0

Provider dataset card + actual viewer: eight rows, four per direction, duplicated reverse direction and one pair duplicated; only three distinct undirected pairs observed. Community MaayMaxaa DataHub; provider assigns Maay and Maxaa-tiri; schema source/target/lang.

Release context: Precise release date not available in card; provider profile shows Aug 13 update, year not visible. Do not assert pre-cutoff.

Access: Public 8-row dataset, Open

License: CC BY 4.0 (provider-stated)

Eligibility: candidate, not included in counts. Technically meets scope, but extremely small prototype; mark pilot and report row count and distinct-pair limitation rather than meaningful coverage.

Sources: https://huggingface.co/datasets/SomaliDatasets/maay-maxaa-translation; https://huggingface.co/SomaliDatasets

### W15 — Ibrahim Dayax Somali ASR resources (model + two associated datasets)

Model card documents 0.96B XLS-R CTC, 15 epochs, provider result 6.83% WER / 1.42% CER on 781 cleaned held-out rows, explicit same-distribution advantage. Synthetic YouTube dataset card reports 4,693 samples, ~28h, ASR-generated transcripts; combined dataset 8,226 samples (~6h) from three sources incl TTS and human speech, dedup, possible upstream overlap. Link all as one ASR project under one project/task rule; do not count datasets separately without consistent unit decision.

Release context: Synthetic dataset cites 2024; model card dated July 19 2026 update; discovery December.

Access: Model card and listed safetensors; datasets visible, downloads not tested

License: Model CC BY-NC 4.0; YouTube dataset card CC BY 4.0 (underlying rights uncertain); combined dataset rights unspecified

Eligibility: candidate, not included in counts. Documented empirical model and data, with independently assessable method. Include caveats about model-reported scores, synthetic labels, provenance and consent/rights; do not recommend redistribution.

Sources: https://huggingface.co/IbrahimDayax/xls-r-1b-somali-stt-asr; https://huggingface.co/datasets/IbrahimDayax/somali-asr-synthetic-youtube; https://huggingface.co/datasets/IbrahimDayax/somali-combined-asr-stt-dataset

### W16 — StyleTTS2-Somali (Zyroxx66)

Provider model card describes adapting StyleTTS2 from English LibriTTS on about 1.25h/1050 clips of one Somali female speaker, gives training losses (not controlled intelligibility evaluation) and multiple .pth weight files/sample audio in file list.

Release context: Not reported; commit history not accessible through retrieval. Date uncertain; verified December only.

Access: Public model weight files listed, no download/test performed.

License: Not stated in reviewed card; speaker consent and source corpus rights not documented.

Eligibility: candidate, not included in counts. Distinct TTS from MMS and Thiomi; method enough for inclusion, but no license or consent confirmed and quality not independently evaluated.

Sources: https://huggingface.co/Zyroxx66/StyleTTS2-Somali; https://huggingface.co/Zyroxx66/StyleTTS2-Somali/tree/main

### W17 — SomaliCrowS (Abdullahi Hassan)

Provider card and viewer: 220 gender-bias sentence pairs across 7 categories, manually constructed and scored with XLM-RoBERTa log probabilities; future crowd validation stated. Distinct evaluation task from E1.

Release context: 2026 according to author citation; exact publication date not established (HF discovery listing June 21 update).

Access: Public dataset files/viewer; Open

License: MIT (provider-stated)

Eligibility: candidate, not included in counts. Strong task-specific documented evaluation resource; annotate limited size and absent external crowd validation.

Sources: https://huggingface.co/datasets/Abdullahicoder/SomaliCrowS

### W18 — Somali Speech Data (Pooled) — Professor / AfroNet

Card documents 22,627 human-transcribed Somali clips (103.2 h) from a single Digital Umuganda Afrivoice source. This is a filtered/repacked portion rather than an independent original corpus; provider distinguishes Kenya African Next Voices recordings but overlap not independently established.

Release context: Hub collection updated Nov 20; exact release date not verified.

Access: Card public, viewer preview only (generation error); shards not downloaded.

License: Card says upstream CC BY 4.0, no new license.

Eligibility: candidate, not included in counts. Check original Digital Umuganda Afrivoice and compare existing S7 AfriVoices-KE before any new count; prefer original rather than repack.

Sources: https://huggingface.co/datasets/Professor/somali-speech-data; https://huggingface.co/datasets/DigitalUmuganda/Afrivoice

### W19 — Ogaal Labs Qaamuuska-NLP

Provider research preview: 46,314 structured records derived by deterministic extraction of Puglielli and Mansuur (2012). Suffix classifiers reported 93.5% verb conjugation, 86.4% noun gender, 86.9% coarse POS accuracy.

Release context: Discovered December 2026; exact release date not asserted here.

Access: Research preview; full lexical dataset public redistribution conditional on rights-holder written permission.

License: Software release terms do not cover dictionary definitions; complete dataset rights not established.

Eligibility: candidate, not included in counts. Review overlap with existing lemmatization and corpus resources; explicit author eligibility review and rights caveat required.

Sources: https://ogaallabs.com/releases/qaamuuska-nlp

### W20 — Ogaal-Corpus

Provider reports >2.2B tokens from VOA Somali, BBC Somali, literature and social media; MinHash deduplication and targeted linguist review. Underlying payload and its size were not independently checked.

Release context: Discovered December 2026; exact release date not asserted here.

Access: Public description; dataset payload or download not established.

License: Not reported in reviewed primary description; source rights not established.

Eligibility: candidate, not included in counts. Documented corpus scale/method, but provenance, release and overlap with other corpora need joint author review.

Sources: https://ogaallabs.com/releases/data-release
