# Paper Studio development

20 phases approved: foundation, storage, basic ink, advanced ink, paper, mobile writing, advanced editing, objects, library, PDF import, export, cloud, protection, design, study/audio, recognition, AI, collaboration, QA, 1.0.0.

555 planned feature entries (provisional total); individual mapping pending. Test 001: all device checks unverified. No drawing or cloud storage in 0.1.0.


## v0.2.0
Test 001: A; 0/12 individually confirmed. Test 002 pending. IndexedDB schema 1; local library only. No cloud backup or ink yet.


## v0.3.0
Test 002: A; 0/10 individually confirmed. Test 003 pending. Single-page ink editor; stroke history persisted in existing note records. Device verification pending.


## v0.4.0
Test 003: A, 12/12 user confirmed. Test 004 pending. Brush simulation first iteration; physical stylus and performance verification pending.


## v0.5.0
Test 004: A, 16/16 user confirmed. Test 005 pending. Page schema 2; legacy first-page ink retained. Template and cover rendering initial implementation.


## v0.6.0
Test 005: A, 0/18 individually confirmed. Test 006 pending. Split view uses shared page coordinates; swipe on navigator, optional right-edge advance. Device verification pending.


## v0.7.0
Test 006: A, 0/18 individually confirmed. Double-tap zoom suppression via touch-action; lasso, transforms, clipboard, three layers, straight line and snapshot undo. Test 007 pending.


## v0.8.0
Test 007: A, 0/20 individually confirmed. Initial page objects: text, images, 16 shape choices, sticky notes, text stamps and tables; object drag, properties and persistence. Object undo and advanced formatting pending. Test 008 pending.


## v0.9.0
Test 008: A, 0/20 individually confirmed. Library management, recursive duplication, move, tags, favorites, pinning, archive, trash, text search and views. Test 009 pending.


## v0.10.0
Test 009: A, 0/24 individually confirmed. PDF.js CDN import, original PDF preservation, raster page backgrounds, PDF text search, image/camera and TXT/MD/CSV plain text import. PDF import requires network; max 25MB/60 pages; device tests pending. Test 010 pending.


## v0.11.0
Test 010: A, 0/26 individually confirmed. Raster PDF via jsPDF CDN, PNG/JPEG page exports, 150/300/600 dpi with pixel limit, print window, PSNOTE/JSON single-note backup and restore. Test 011 pending; device tests pending.


## v0.12.0
Test 011: A, 0/28 individually confirmed. Firebase configuration UI, Google popup auth, guest local mode, explicit manual upload/download without overwriting existing differing IDs. Firebase project and rules not deployed. 850KB per note limit, no automatic sync or Storage yet. Test 012 pending.


## v0.13.0 Data Guardian
Test 012-F: A, Google login confirmed 1/10; cloud transfer unverified. Local snapshots (5), opt-in 10-minute timer, PSBACKUP export/import, structural validation, copy restore, storage estimate. Encryption and automatic cloud conflict resolution deferred. Test 013 pending.


## v0.14.0 Design Evolution
Test 013: A, 0/24 confirmed. Six themes, simple/pro/focus modes, local preferences, responsive header, reduced motion. Browser verification pending; advanced toolbar customization deferred.


## v0.15.0 Study Studio
Test 014: A, 0/22 individually confirmed. Notebook flashcards, page mask objects, Unicode formula text, MediaRecorder local audio (5 minutes / size limit), playback and manual page bookmarks. No LaTeX renderer or automatic stroke/audio synchronization. Browser testing pending.


## v0.16.0 Recognition Engine
Test 015: A, 0/24 confirmed. Tesseract.js browser OCR, Japanese/English, page/ink/document sources, editable recognition results, search integration and text insertion. CDN/model downloads required; handwritten OCR experimental; math, chemistry, shape recognition and translation deferred. Runtime unverified.


## v0.17.0 Paper Intelligence
Test 016: A, 0/24 confirmed. Local rule-based extractive summary, keyword retrieval, definition-based flashcard and quiz candidates, text cleanup, insertion and history. No generative AI or external API. Runtime verification pending.


## v0.17.1 Handwriting Recognition+
Test 017 B, 0/22 confirmed. Handwriting crop, contrast, threshold, scale, padding, multi-pass OCR with selectable candidates and layout options. Same OCR model; accuracy improvement unmeasured. Test 018 pending.


## v0.18.0 Connected Workspace
Test 018 A, 0/15 confirmed. Local note links, tasks, ICS export, page comments, rule-based tag suggestions and PSNOTE file sharing. No realtime collaboration, direct calendar sync or new access rules. Runtime verification pending.


## v0.18.1 OCR repair
Reported missing recognition result. Browser UMD bundle, PNG input, bounded loading/recognition waits and explicit empty-result message. Root cause and runtime fix not yet verified.


## v0.18.2 OCR input repair
User reports empty result on handwritten Japanese in split mode. Default ink source, current viewport crop, page preprocessing and OCR input preview. Same printed-text OCR model; recognition accuracy and runtime not verified.


## v0.18.3 Offline handwriting lab
Option A selected. Experimental local single-character template dictionary (up to 300 samples), nearest shape candidates. No pretrained Japanese handwriting model integrated yet; Tegaki/Zinnia and ctegaki require browser port and license review. Existing OCR retained. Runtime and accuracy unverified.


## v0.18.3.1 Personal Handwriting+
Test 022 B, 0/6 confirmed. Dedicated practice canvas replaces page sampling in dictionary mode; undo, clear, per-character counts/deletion, duplicate detection, shifted template comparison and optional stroke-count scoring. Existing dictionary retained. No pretrained model; runtime and accuracy unverified.


## v0.18.4 Japanese Handwriting Engine
Test 023 A, 0/12 confirmed. Experimental TensorFlow.js GraphModel import from local model.json, weights and labels.json (6507 entries); IndexedDB model persistence and single-character candidates. Model binaries not bundled; first load of runtime requires network, offline cold start not verified. No automatic model installation or sentence recognition. Source model: https://github.com/dariyooo/DaKanji-Single-Kanji-Recognition (MIT). Character recognition powered by machine learning from CaptainDario (DaAppLab). Runtime untested.


## v0.18.4.1 Automatic Model Setup
Test 024 A, 0/7 confirmed. Ordered labels from ysknkd/kanji; automatic same-origin model loading and GitHub Actions asset preparation from models-v1.0 release. Workflow completion, Pages deployment and inference not verified. Credit CaptainDario (DaAppLab), conversion ysknkd. Offline cold start not verified.


## v0.18.5 Kana Recognition+
Test 025 A, 0/12 confirmed. DaKanji model manifest exists in repository. Kana-only candidate filtering (default), hiragana/katakana/all modes, up to eight candidates, tap-to-append sequential character entry and copy. No model retraining or automatic sentence segmentation. Runtime and accuracy unverified.


## v0.18.5.1 Recognition UI+
Additional test 024 B, 0/7 confirmed. Responsive square writing pad, visual center guides excluded from inference, larger candidate buttons, result delete and clear, status accessibility. Runtime and Pages deployment unverified.


## v0.18.5.2 Recognition Accuracy+
Test 027 C, 0/12 confirmed. Centered aspect-preserving stroke rasterization, fixed normalized stroke width, five size/width/offset variants, reciprocal-rank aggregation, fast single-pass mode, stale candidate clearing. No retraining; accuracy, latency and runtime unverified.
