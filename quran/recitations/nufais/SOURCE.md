# Sheikh Ahmad al-Nufais (أحمد النفيس) — one file an aya

`SSSAAA.mp3`, 6236 files: sura `SSS`, aya `AAA`. Hafs 'an 'Asim, murattal. mp3, 64 kb/s, mono, 22.05 kHz;
al-Fatiha (`001*.mp3`, cut by hand) 32 kb/s.

## Source

mp3quran.net, reciter read 259 («حفص عن عاصم - مرتل»): the 114 whole-sura files
`https://cdn.mp3quran.net/audio/ahmad-nufais/r1/SSS.mp3`, and the site's own aya timings
`https://www.mp3quran.net/api/v3/ayat_timing?surah=S&read=259`. Downloaded 4 Dec 2026.

## Terms

mp3quran.net has no licence or terms page. Its privacy policy (https://www.mp3quran.net/ar/privacy, section «الحقوق»,
read 4 Dec 2026) says:

> «جميع الحقوق متاحة للجميع و يحق لأي زائر أو مطور استخدام اي مادة أو رابط من الموقع»

(all rights are open to everyone, and any visitor or developer may use any material or link from the site). The same page
covers mp3quran.net, mp3quran.org and qurango.net. Published here by the app owner's decision (4 Dec 2026), with
mp3quran.net named as the source. Contact: mp3quran.net's own contact page.

## How the files were cut

- Each sura decoded once; each aya cut at mp3quran.net's timing for it, the cut moved to the middle of the longest
  pause or breath (≥160 ms) within ±400 ms of the mark; where the reciter joins two ayat without a breath, the quietest
  point just after the mark, with a 60 ms soft end. 15 ms fade in. Encoded through a `.part` file. The last aya of
  each sura runs to the end of the voice. (First cut 4–8 Dec at 32 kb/s and ±240 ms; cut again 14 Dec at 64 kb/s
  after the owner heard al-Baqara choppy, with a metallic sound.) Three boundaries keep ±240 ms, where the wider window
  found a pause inside a word: 82:1, 84:2, 96:4.
- Aya 1 of each sura starts after the basmala (as the other recitations here); 1:1 (al-Fatiha) *is* the basmala.
  His recording of al-Fatiha has no basmala, so `001001.mp3` is the basmala from the opening of at-Tariq (86),
  and al-Fatiha's 7 ayat were cut by hand from its pauses (each heard back by the listening model).
- Al-Baqara (2): mp3quran.net has since given timings for the file as it is now (its first cut, 8 Dec, was found by
  the listening model, and a third of those cuts fell inside the voice); 17 of its 285 boundaries are ayat he joins
  without a breath.
- 14 Dec, the 64 kb/s cut: every aya's start heard back again (all 6229 outside al-Fatiha), and every boundary that
  moved from the 32 kb/s cut by more than 200 ms (168) heard on its own.
- Checked by ear with the listening model: a random 80; every aya whose length is far from Muhammad Jibreel's
  for the same aya (where a repeat or a wrong mark shows), with its neighbours; the start of every aya (its first
  words heard back, all 6236); and the end of the aya before each moved boundary.
  Where the reciter repeats an aya or part of one, mp3quran.net's mark sometimes falls inside the repeat, or a word
  off; each of these starts was moved to his first reading of the aya (36): 6:32, 6:101, 6:103, 6:132, 7:177,
  11:69, 14:7, 16:79, 17:14, 19:92, 20:24, 20:98, 21:94, 21:96, 21:106, 23:57, 25:18, 34:23, 34:43, 37:23, 38:45,
  38:55, 42:3, 43:46, 46:2, 55:31, 55:77, 68:40, 69:16, 69:18, 69:31, 70:39, 73:10, 79:18, 79:37, 88:13.
  Al-Baqara 1 starts at «الم», after the isti'adha and the basmala.
