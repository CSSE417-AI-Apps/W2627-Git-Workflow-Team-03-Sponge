# Podcast Proposals — rhit-rodrigb
## 1. Blank Check with Griffin & David
- **Link:** https://blankcheck.beam.ly/ (official site, all episodes)
  - Episode count source: https://blank-check.fandom.com/wiki/Episodes
- **Why it would be interesting to search and ask questions about:**
  Hosts Griffin Newman and David Sims go through a director's whole filmography in order, one movie per episode, and each run is its own named series. That makes it a good fit for questions that span episodes, like *"How did their opinion of Spielberg change over the course of the series?"* or *"Which episodes talk about practical effects?"* Episodes are long (often 2–4 hours), conversational and full of tangents and running jokes. That's a hard but realistic test of whether chunking and retrieval can find the parts that matter.
- **Transcript source and format:**
  Audio only. MP3 episodes come from the podcast's RSS feed, and we would transcribe them ourselves with a speech-to-text model such as Whisper, which can output `.vtt`/`.srt` with timestamps. With this many long episodes, transcribing everything would take a lot of compute time. We may need to start with a subset, such as a few directors' series.
- **Approximate episode count:**
  ~610 episodes.
## 2. Throughline (NPR)
- **Link:** https://www.npr.org/podcasts/510333/throughline
- **Why it would be interesting to search and ask questions about:**
  Each episode traces the history behind a current event, answering the question "How did we get here?" Because many episodes connect to the same regions, movements and themes, it suits questions like *"Which episodes explain U.S. involvement in the Middle East?"* or *"What episodes cover the history of voting rights?"* The answers are factual and can be checked, which makes it easier to judge whether the system's answers are right.
- **Transcript source and format:**
  NPR publishes a human-written transcript for each episode, linked from the episode's page on npr.org. Transcripts are HTML web pages with no timestamps, so we would scrape and clean the text. Because they're written by people rather than generated automatically, they should have fewer errors than Whisper output or YouTube auto-captions.
- **Approximate episode count:**
  ~520 episodes.
