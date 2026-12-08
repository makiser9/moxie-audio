# moxie-audio

Public static example-sentence audio assets for **Moxie (默写)**, downloaded on demand and cached locally in Cache Storage (`moxie-audio-remote`) so the iOS IPA remains compact while supporting offline playback after first listen.

- `ja/ja-JP-NanamiNeural/sentences/`: 8,271 JLPT N5–N1 example sentence clips synthesized with Microsoft Edge TTS (`ja-JP-NanamiNeural`).
- `fr/fr-FR-DeniseNeural/sentences/` & `fr/fr-FR-DeniseNeural/fr-sentence-audio.json`: 45,369 *Le Nouveau Taxi! / 你好！法语* Books 1–4 (A1–B2) clips — 5,154 example sentences, 8,441 collocations (phrases), 4,643 noun and adjective forms, 25,802 conjugation-table rows and 1,329 participles and other verb forms — synthesized with Microsoft Edge TTS (`fr-FR-DeniseNeural`, 64 kbps 44.1 kHz mono AAC `.m4a`). Each file is `<sha1(text)[:16]>.m4a`; the manifest maps each text to its file. Rows with an obligatory liaison (*nous‿avons*, *ils‿étaient*, *les‿institutrices*) were checked against a reading without it and re-read where the voice had dropped it.
- `ko/melotts-kr/sentences/` & `ko/melotts-kr/ko-sentence-audio.json`: 10,448 Korean example sentence clips synthesized with MeloTTS KR (64 kbps 44.1 kHz mono AAC `.m4a`). The manifest maps each sentence (NFC, spaces removed) to its file.
