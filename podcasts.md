# Candidate Podcasts for Transcript Search / Q&A

Two podcasts we could build a "search and ask questions about the transcripts" project on.
One has transcripts we can get as `.vtt` caption files. The other we'd get as audio and transcribe ourselves.

---

## 1. Lex Fridman Podcast (transcripts as `.vtt`)

- **Link:** https://lexfridman.com/podcast
- **Episodes:** about 490+ numbered episodes (a recent one is #495). Aggregator sites give different totals, so check the official site for the exact number.

### Why it's interesting to search
- Long-form interviews (often 2–4+ hours) with AI researchers, scientists, founders, historians and others, so there's far too much to skim by hand.
- Many guests come back, and topics like AGI, consciousness and programming come up again and again. Questions that span episodes are a good fit, e.g. *"What have different guests said about the risks of AGI?"* or *"Which episodes discuss reinforcement learning?"*
- The topics overlap with this class (CSSE 417 – AI systems), so it's easy for us to judge whether answers are right.

### Where transcripts come from, and in what form
- **Caption files (`.vtt`):** Episodes are also posted on YouTube. Tools like `yt-dlp` can download just the captions (no video) in WebVTT format, e.g.
  `yt-dlp --skip-download --write-subs --write-auto-subs --sub-format vtt <video-url>`
  These may be YouTube's auto-generated captions, so expect some mistakes in names and technical terms.
- **Published text transcripts:** The official podcast page links a transcript for each episode (HTML web pages, no timestamps in caption format).
- **Community transcripts:** Andrej Karpathy's "Lexicap" project once offered Whisper-generated captions for early episodes. I couldn't reach that content when I checked, so don't count on it.

`.vtt` timestamps are useful because search results can point to the exact moment in the episode.

---

## 2. Darknet Diaries (audio only: we transcribe it)

- **Link:** https://darknetdiaries.com
- **Episodes:** about 180+ episodes (episode 181 came out in October 2026). Aggregator counts don't agree, so verify on the official site.

### Why it's interesting to search
- Story-driven episodes about real hacking incidents, cybercrime groups, social engineering and security research.
- Lots of named entities (groups, malware, people, companies), so it's a good test of whether search can find *"which episodes involve ransomware gangs?"* or *"what techniques did attackers use to get initial access?"*
- Narrative audio with several speakers is a harder, more realistic transcription case than a clean caption file.

### Where transcripts come from, and in what form
- **Audio:** MP3 episodes from the podcast's RSS feed (the same feed podcast apps use). We would transcribe them ourselves with a speech-to-text model such as OpenAI's open-source Whisper, which can output `.vtt`/`.srt` with timestamps.
- **Third-party transcripts:** Sites like Tapesearch and Podcastrex host machine-generated transcripts. Some are paywalled and none are guaranteed accurate, so we'd only use them to spot-check our own transcription.
- **Things to watch for:** transcription takes compute and time (~180 episodes × ~1 hour each), and we'd need to decide on handling speaker labels and music/ad segments.

---

## Sources
- [Lex Fridman Podcast (official)](https://www.lexfridman.com/podcast)
- [Shortform: Lex Fridman Podcast episode list](https://www.shortform.com/podcast/lex-fridman-podcast)
- [Podcast namespace spec (`podcast:transcript`, `text/vtt`)](https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/1.0.md)
- [Podcastrex: Darknet Diaries transcripts](https://podcastrex.com/shows/darknet-diaries/transcripts)
- [Tapesearch: Darknet Diaries 175: Bayrob](https://www.tapesearch.com/episode/175-bayrob/axngB7zFJaZZLkzU9Gqi5P)
