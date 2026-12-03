# moxie-audio

Public static example-sentence audio assets for **Moxie (默写)**, downloaded on demand and cached locally in Cache Storage (`moxie-audio-remote`) so the iOS IPA remains compact while supporting offline playback after first listen.

- `ja/ja-JP-NanamiNeural/sentences/`: 8,271 JLPT N5–N1 example sentence clips synthesized with Microsoft Edge TTS (`ja-JP-NanamiNeural`).
- `fr/fr-FR-DeniseNeural/sentences/` & `fr/fr-FR-DeniseNeural/fr-sentence-audio.json`: 13,595 *Le Nouveau Taxi! / 你好！法语* Books 1–4 (A1–B2) clips — 5,154 example sentences and 8,441 collocations (phrases) — synthesized with Microsoft Edge TTS (`fr-FR-DeniseNeural`, 64 kbps 44.1 kHz mono AAC `.m4a`).
- `ko/melotts-kr/sentences/` & `ko/melotts-kr/ko-sentence-audio.json`: 5,075 Korean example sentence clips synthesized with MeloTTS KR (64 kbps 44.1 kHz mono AAC `.m4a`). The manifest maps each sentence (NFC, spaces removed) to its file.
