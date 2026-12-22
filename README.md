# maeen-data

Optional data files for the MAEEN (مَعين) app, downloaded by the app only when the user asks for them.
Each file is stored in this repository and downloaded from raw.githubusercontent.com. Every file is listed here with its source, its licence and its SHA-256.
A file whose licence has not been confirmed is never published here.

## knowledge-v1

- File: `knowledge/knowledge-v1.pack`, 23,358,241 bytes
- SHA-256: `9d19a2a5c57c74b765e72bc3e6c6791e46721c0b55bd8b8951551405eaf8fcd5`
- Contents: the tafsirs of al-Tabari (Jami' al-Bayan), Ibn Kathir, al-Baghawi (Ma'alim al-Tanzil) and al-Sa'di, verse i'rab, word sarf, and asbab al-nuzul, one gzip-compressed JSON file per surah, in a single pack.
- Source: `quran.db` from the dataset [tafsircenter/tafsir-mcp-data](https://huggingface.co/datasets/tafsircenter/tafsir-mcp-data) on Hugging Face.
- Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Attribution: **Tafsir Center for Quranic Studies (https://tafsir.net)**.
- Changes: HTML tags removed, line breaks normalised, split per surah and gzip-compressed, then packed into one file (an 8-byte big-endian index length, a JSON index, then the compressed files). Text otherwise unchanged.
- Build tools: `tools/build_quran_db_assets.py` and `tools/build_knowledge_pack.py` in the MAEEN repository.

## عربي

ملفات اختيارية لتطبيق مَعين، يُنزّلها التطبيق عند طلب المستخدم فقط. كل ملف مذكور هنا بمصدره وترخيصه وبصمته، ولا يُرفع ملف لم يثبت ترخيصه.
حزمة المعرفة `knowledge-v1`: تفاسير الطبري وابن كثير والبغوي والسعدي، وإعراب الآيات، وصرف الكلمات، وأسباب النزول، من مركز تفسير للدراسات القرآنية (tafsir.net) بترخيص CC BY 4.0.

## adhan

- Files: `adhan/*.mp3` (19 recordings), checksums in `adhan/SHA256SUMS`.
- Source: [Kiwifu/adhan-mp3](https://github.com/Kiwifu/adhan-mp3) on GitHub. The repository states that the recordings are "Free for Islamic apps, prayer-time software, and personal use". The MAEEN developer confirmed their use on 2026-12-22.
- Changes: loudness normalised to about -14 LUFS (true peak below 0 dBFS), mono, re-encoded as MP3 (64 kbps for high-quality sources, 32 kbps for low-bitrate sources). No cutting or other editing.
- The app downloads a recording only when the user chooses it.

الأذانات: 19 تسجيلًا من مستودع Kiwifu/adhan-mp3 الذي ينص على أنها مجانية للتطبيقات الإسلامية وبرامج مواقيت الصلاة والاستخدام الشخصي، وبموافقة مطوّر مَعين. وُحّد ارتفاع الصوت وأعيد الترميز دون قص.
