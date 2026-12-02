# Speak Studio 🎙️

**Practise professional spoken English on realistic AI voice calls**: job interviews, client calls, team meetings, difficult conversations and small talk. You talk out loud, an AI character answers out loud in their own voice and personality, and when you hang up you get a coach's debrief.

**Live app:** https://anandhuanil14377.github.io/speak-studio/

## Why it feels real

- **Characters, not a chatbot.** 8 people with their own name, role, accent, personality and hidden goals: an HR manager, a senior engineer, a sceptical US client, your team lead, an angry UK client, a recruiter, a chatty colleague and a stranger at a meetup. You can also describe any situation yourself.
- **No corrections mid-call.** They stay in character, react, ask follow-ups, push back on vague answers and ask you to clarify, just like real people do.
- **Listening practice.** Captions are off by default. Use *Repeat* the way you'd ask someone to say it again.
- **Difficulty levels.** Friendly, Realistic or Tough (busier, faster, more demanding).

## The debrief after every call

- Estimated CEFR level (B1, B2…) and scores for grammar, vocabulary, fluency and professionalism
- What the other person honestly thought of you, in their own words
- Recurring mistakes with corrected examples (including common Indian-English habits like *"I am having experience"* and *"revert back"*)
- A "say it like a pro" version of every answer, read aloud
- Speaking speed (words per minute) and filler-word count
- Phrases to use next time, plus a pronunciation warm-up drill

## Works on any device

| Device | Browser | Voice input |
|---|---|---|
| Laptop | Chrome / Edge / Safari | ✅ |
| Android | Chrome | ✅ |
| iPhone / iPad | Safari | ✅ (allow mic + speech recognition) |

**Install it like an app:** open the link, then tap *Share → Add to Home Screen* (iPhone) or *⋮ → Add to Home screen* (Android).

## Setup (2 minutes, free)

1. Get a free Google Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. Open the app, paste the key, and tap **Save & test**.
3. Pick someone and start talking.

Your key is stored only in your own browser (`localStorage`). It is never in this repository and never sent anywhere except Google's API. On Gemini's free tier, Google may use your prompts to improve its products, so don't say anything private on a call.

## How it works

A single static page with no backend and no build step.

| Part | Technology |
|---|---|
| Speech-to-text | Web Speech API (`SpeechRecognition`), with silence detection to end your turn |
| AI characters and feedback | Google Gemini `generateContent` REST API, called straight from the browser |
| Voices | Web Speech API (`speechSynthesis`), with a voice picked per character by gender and accent |
| Hosting | GitHub Pages, installable as a PWA |

Every turn runs two Gemini requests at once: a fast, in-character reply that keeps the call flowing, and a structured JSON evaluation that stays hidden until the debrief. That keeps the conversation natural while still recording detailed feedback.

## Run locally

```bash
git clone https://github.com/AnandhuAnil14377/speak-studio.git
cd speak-studio
python3 -m http.server 8000   # then open http://localhost:8000
```

Speech recognition needs `https://` or `localhost`.

## License

MIT
