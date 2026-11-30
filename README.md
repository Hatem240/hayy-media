# hayy-media

كل الملفات اللي بيحمّلها تطبيق «حيّ» للصلاة على موبايل المستخدم لما يطلبها، متقسّمة بالنوع.
Every file the Hayy prayer app downloads to the user's phone on request, sorted by kind.
The app checks each file against its sha256 before it keeps it.

| Folder | What | Source | Terms |
|---|---|---|---|
| `quran/pages/` | The Mushaf's 604 pages (`p001.png` … `p604.png`) + `pages.tsv` (size and sha256 of each) | King Fahd Glorious Qur'an Printing Complex — Madinah Mushaf (Hafs), green edition 1441 AH, PDF; each page cut from it without any change | © King Fahd Complex, under the Complex's terms |
| `quran/fonts/` | King Fahd Complex QCF v2 fonts, one per page (`QCF2001.ttf` … `QCF2604.ttf`) + `QCF2BSML.ttf` (sura heads and basmala) | As published in `nuqayah/qpc-fonts` | © King Fahd Complex — free use in software per the Complex's copyright page; not modified |
| `tafsir/` | Tafsir al-Muyassar and Tafsir Ibn Kathir, one file per sura (`<book>/<sura>.json`) | `spa5k/tafsir_api` at commit `eb82bb6` | MIT (the repository) |
| `tafsir/ar-tafsir-al-wasit/`, `tafsir/ar-tafsir-as-saadi/`, `tafsir/ar-tafsir-al-mukhtasar/` | Tafsir al-Wasit (Muhammad Sayyid Tantawi), Tafsir as-Sa'di, al-Mukhtasar fi Tafsir al-Quran al-Karim (Tafsir Center for Quranic Studies), one file per sura | `spa5k/tafsir_api` at commit `311a038` (from QUL, tarteel.ai resources 26, 308, 251) | MIT (the repository); QUL lists no copyright information for these three |
| `tafsir/ar-tafsir-al-shaarawi/` | Tafsir al-Sha'rawi («الخواطر», Muhammad Mutawalli al-Sha'rawi; Akhbar al-Yawm print) — suras 1–60 and 66:1 as far as the written work goes (4,874 ayat; an aya it does not reach has an empty text), one file per sura | [Quranpedia.net](https://quranpedia.net) data dump, book 27803 (`tafsir-book-27803.json.gz`, sha256 `e3b9e286…a87e`), dump version 2026-11-21 | Quranpedia.net data licence (use in apps free; republishing credits Quranpedia.net and the dump version); the work itself is al-Sha'rawi's. The page markup was turned into line breaks by `_from_quranpedia.py` beside the files — the words are as received, the publisher's footnotes kept inside `[[…]]` |
| `hadith/` | Sahih al-Bukhari, Sahih Muslim, the Forty Nawawi, the Forty Qudsi — one file per book section (`<book>/<n>.min.json`) | `fawazahmed0/hadith-api` at commit `df57907` | Unlicense |
| `asr/` | The listening model for the voice search and «follow me» (`whisper-base-ar-quran-q5_1.bin`) + its NOTICE | `tarteel-ai/whisper-base-ar-quran`, converted to ggml q5_1 with whisper.cpp (details in the NOTICE) | Apache License 2.0 |
| `quran/recitations/jibreel_tvquran/` | Muhammad Jibreel's second recording, one file an aya (`SSSAAA.mp3`, 6236) | The owner's own collection of the whole-sura files of TvQuran.com («Mohamed Jebril - www.TvQuran.com»); each sura cut at its ayat by what is said (the Quran listening model above, every file heard again and matched to its aya), each stretch copied as it is — no new encoding, nothing added or removed | TvQuran.com's recording; published by the owner's decision (2 Nov 2026), no written permission held |
| `video/intro/` | Short opening clips (Dhuhr, Isha, Jumuah) | Made by the app's owner | The owner's |
| `images/prayer_bg/` | Background pictures | The app's own | The owner's |
| `owner/` | Recordings the owner has not opened to people yet, played only from his own page in the app: `buruj-tafsir-abdelrahman-abdulbasit.m4a` — Tafsir Ibn Kathir (al-Mukhtasar) of Surat al-Buruj read by Abdelrahman, each aya quoted recited by Abdulbasit Abdussamad (murattal, the aya files of verses.quran.com cut at quran.com's word times) | Abdelrahman's reading for the owner; Abdulbasit's recitation as served by quran.com | The owner's decision (30 Nov 2026) |
| `hayy_media.json` | The list the app reads: each file's path, size, sha256, source and rights | — | — |

The files are kept exactly as received (al-Sha'rawi's only freed from its web markup, as above): no change to the Qur'an text, the page drawing, the fonts, the tafsir or the hadith.
