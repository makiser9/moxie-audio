# Dictionaries

What the app **Moxie (默写)** looks words up in when its own word books do not have them, one file per study language and language of the meanings, fetched when first needed. `list.json` names the current version of each. Made with `tools/dictionary/` in the app's repository; a file here is never replaced, a changed one gets the next number.

The folders `<languages>.<version>/` hold the same dictionaries cut into pieces of about 16 KB for the Android app, which fetches only the pieces a word needs; `pieces.json` names the current version of each. Made with `android/content-tool` in the app's repository (`dictionaries <this folder> <this folder>`), again whenever a dictionary changes.

| Files | Made from | Licence |
| --- | --- | --- |
| `ko-*` | 한국어기초사전 (Basic Korean Dictionary), National Institute of Korean Language, https://krdict.korean.go.kr | CC BY-SA 2.0 KR |
| `en-*` | ECDICT by skywind3000, https://github.com/skywind3000/ECDICT | MIT |
| `fr-*`, `es-*` | Wiktionary (Chinese and English editions), as extracted by https://kaikki.org | CC BY-SA 4.0 |
| `ja-*` | JMdict, the Electronic Dictionary Research and Development Group, https://www.edrdg.org/jmdict/j_jmdict.html; Chinese meanings from the Chinese Wiktionary | CC BY-SA 4.0 |
| `zh-*` | CC-CEDICT, https://cc-cedict.org | CC BY-SA 4.0 |

The order of words uses the frequencies of wordfreq (https://github.com/rspeer/wordfreq, CC BY-SA 4.0). The entries were shortened, cleaned and put into one form; 13,661 Chinese meanings of French, Spanish and Japanese words were written for the app. The files made from CC BY-SA sources are under the same licence.

## ECDICT's licence

Copyright (c) skywind3000

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
