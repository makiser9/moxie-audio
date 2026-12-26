# Dictionaries

What the app **Moxie (默写)** looks words up in when its own word books do not have them, one file per study language and language of the meanings, fetched when first needed. `list.json` names the current version of each. Made with `tools/dictionary/` in the app's repository; a file here is never replaced, a changed one gets the next number.

| Files | Made from | Licence |
| --- | --- | --- |
| `ko-*` | 한국어기초사전 (Basic Korean Dictionary), National Institute of Korean Language, https://krdict.korean.go.kr | CC BY-SA 2.0 KR |
| `en-*` | ECDICT, Copyright (c) Linwei, https://github.com/skywind3000/ECDICT | MIT |
| `fr-*`, `es-*` | Wiktionary (Chinese and English editions), as extracted by https://kaikki.org | CC BY-SA 4.0 |
| `ja-*` | JMdict, the Electronic Dictionary Research and Development Group, https://www.edrdg.org/jmdict/j_jmdict.html; Chinese meanings from the Chinese Wiktionary | CC BY-SA 4.0 |
| `zh-*` | CC-CEDICT, https://cc-cedict.org | CC BY-SA 4.0 |

The order of words uses the frequencies of wordfreq (https://github.com/rspeer/wordfreq, CC BY-SA 4.0). The entries were shortened, cleaned and put into one form; 13,661 Chinese meanings of French, Spanish and Japanese words were written for the app. The files made from CC BY-SA sources are under the same licence.
