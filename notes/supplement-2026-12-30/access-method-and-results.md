# December 2026 actual resource access supplement

Scope: all 49 IDs in the December registry (35 focused and 14 multilingual). Ledger `access-tests.csv` has 80 endpoint-level observations, for every ID exactly at least once; timestamps are UTC on 30 December 2026. The original registry is unchanged.

Methods: unauthenticated HTTP GET; bounded 64-byte ranges for public dataset files and archive; full responses of small public data files (5 MB hard cap), selected model configuration JSON files, public metadata and project documents. Read buffers were not retained. SHA-256 prefix is an integrity fingerprint of bytes actually read, not proof of whole dataset integrity except full responses. A successful partial range establishes access to that file prefix only; it does not establish complete dataset download, schema quality, model inference, permission to redistribute or availability on 26 October.

## Actual data-file retrieval

10 IDs returned HTTP 206 with 64-byte data or archive ranges:
- T1 SomaliWeb v1 validation parquet; E1 SomaliBench v0 parquet; M1 Tufaax parquet; M4 public STEM terminology sample CSV; R2 CIRAL Somali passages JSONL.
- X06 XL-Sum Somali archive (bzip2 magic, total 5,603,301 bytes; no archive extraction); X07 Belebele Somali JSONL; X08 SIB Somali train TSV; X09 MasakhaNEWS Somali dev TSV; X12 FLEURS Somali test parquet.
- Where parquet header was visible, magic bytes were checked.

Four of the above additionally had full small-file retrieval and format validation:
- M4 STEM public sample CSV: 56,933 bytes, 100 nonempty data rows, 9 columns.
- M1 Tufaax train parquet: 657,791 bytes; valid Parquet beginning/end magic and plausible footer length. Row data not decoded; this does not independently establish 8,912 rows.
- X08 SIB-200 Somali test TSV: 34,141 bytes, 204 rows, 3 columns.
- X07 Belebele Somali JSONL: 933,248 bytes, 900 JSON objects.
All completed with HTTP 200; no data retained, no personal material exposed in results.

## Actual model/project files

Eight public model configurations returned full HTTP 200 and valid JSON: L1 SomBERTa, L2 SomGPT, S6 Ogaal ASR, S8 BuzzASR, P1 MMS TTS Somali, X03 AfroXLMR, X04 NLLB-200, X14 MMS ASR. These prove configuration availability, not weight download or inference. X05 original FLORES README and X13 Whisper tokenizer source also returned full responses; these are project files, not datasets or weights.

## Gated access, uncertainty and failure

- X10 AfriHate: public repo metadata returned HTTP 200, but exact Somali train file GET returned HTTP 401 Unauthorized. Hub API metadata independently reports `gated=auto`. So change access description from unrestricted/public file access to gated (automatic approval workflow, anonymous file retrieval failed). Do not conflate Apache-2.0 metadata with unauthenticated access.
- T3 SOMAST corpus: Hub metadata `gated=auto`; do not attempt restricted content. Distinguish open-license configuration from anonymous availability.
- S7 AfriVoices-KE: Hub metadata `gated=manual`; do not attempt content.
- S10/M2 Thiomi 5k: Hub metadata ungated but subset-specific licensing not explicitly shown. Metadata only; no sample fetched.
- T6 Somali Web Corpus V1: ungated, uploader MIT label, but underlying news rights uncertain. Metadata only.
- X01 CC100/X02 AfriBERTa: public metadata, uncertain data licensing; no dataset file fetched. T2, T5, S4, S5, S9 and C3: catalogs or repository landing only. T4 and M5: landing only. Study-only and unreported/unreleased artifacts not attempted; no access claimed.
- X06 originally lacked a suitable Somali plain-data file in automated listing; explicit archive endpoint found afterward and verified by range. Both observations preserved.

No credentials, restricted data, model weights, external contact, publication or registry edits. Do not mark every dataset downloadable: 10 dataset IDs had an actual file prefix retrieved; four had complete small file retrieval. No inference run or comprehensive validation of all corpus contents was performed.
