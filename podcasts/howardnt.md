# Podcast candidates for Lab 1 (howardnt)

## 1. Software Engineering Radio (IEEE Computer Society)

- **Link:** https://se-radio.net
- **Why it's interesting to search:** It has run since 2006, with each episode an interview with a practitioner on one software engineering topic: architecture, testing, databases, security, DevOps and, recently, LLMs and agents. Because topics come back over 20 years, it suits questions like "How has advice on microservices changed since the 2010s?" or "Which episodes cover secrets management?" The topics are close to what we study in CSSE.
- **Where transcripts come from:** A mix. Newer episodes have a **text transcript** on the episode's page on se-radio.net (HTML, which we'd scrape). There are signs that the transcripts are also kept on GitHub, but I haven't confirmed that. **Older episodes look audio only**, so we would run Whisper on the MP3s from the RSS feed (https://seradio.libsyn.com). We need to check which episode the transcripts start at.
- **About how many episodes:** about 740 (numbered in order, and episode 743 came out on Oct 21, 2026). They come out about every two weeks.

## 2. Practical AI (Changelog Media)

- **Link:** https://changelog.com/practicalai
- **Why it's interesting to search:** It's a weekly interview show about applied machine learning and LLMs: tools, deployment, RAG, evaluation and AI in industry. It is directly on-topic for CSSE 417. We could ask our own system questions about the course material, like "What have guests said about evaluating RAG systems?"
- **Where transcripts come from:** Changelog publishes **Markdown text transcripts** for its shows in a public GitHub repo (https://github.com/thechangelog/transcripts; forks such as https://github.com/hhrutter/transcripts mirror it). They include speaker names and `[HH:MM:SS]` timestamps and are licensed CC BY-SA 4.0. There is also a Hugging Face dataset built from them (https://huggingface.co/datasets/willtheorangeguy/All-Practical-AI). `git clone` gets us the whole set, with no scraping or Whisper needed.
- **About how many episodes:** a few hundred, weekly since 2018. Counts I found vary (one site lists 680, which probably includes bonus content), so we should count the files in the repo.

## Notes for the team

- Practical AI is cheap to add because its transcripts are already text. With SE Radio, we could use only the episodes that have transcripts, or Whisper some of the older audio-only ones if we have time. Its back catalog is far too large to transcribe all of it.
- Together these two give roughly 1,000 episodes, which covers the "hundreds of episodes" requirement on its own.
