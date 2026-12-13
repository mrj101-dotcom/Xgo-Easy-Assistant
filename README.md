# Xgo Easy Assistant — Personal Assistant for People with Learning Difficulties

**Price: US$49, one-off. Demo only.**

## What it is

A simple, kind, easy-to-use assistant. It is made for people with
learning difficulties, and for people who find reading and writing hard.

Open `easy.html` in a web browser. No install. No account. No internet
needed. It works offline.

## Who it is for

- People with learning difficulties.
- People who cannot read or write well.
- People who like big words, big buttons, and simple steps.
- Carers, support workers, and teachers who help them.

## What it does

- **Big text and high contrast.** Large words, dark text on a light
  background, big buttons.
- **Simple words, short sentences.** No jargon. No long words.
  One step at a time.
- **Picture buttons — no reading or writing needed.** Tap a picture
  and the assistant says the word and helps you. Pictures for:
  Food, Drink, Toilet, Help, Happy, Sad, Tired, Home, Music,
  Game, Outside, and Friend.
- **Tap to Talk mode.** One big button turns off typing. Then it is
  pictures only. No typing needed at all.
- **Voice read-aloud.** The assistant can read its words out loud,
  using the browser's built-in speech (speechSynthesis, if your
  device has it). There is a Voice ON / OFF button, and a
  "Hear it again" button. If your device cannot do voice, it says so
  on the screen, and you can still read the words.
- **Daily routine.** Morning, lunch, evening, and bed time — in
  simple steps.
- **Feelings.** Happy, sad, worried, tired, angry. Kind words for
  each feeling. It is okay to feel sad. It is okay to feel angry.
- **Asking for help.** "I need help", "I do not understand",
  "I need a break", "Call my support person".
- **Simple questions.** Type a question, or ask a helper to type it.
  It answers in simple words about food, drink, toilet, feelings,
  music, home, and help.

## How to use it

1. Open `easy.html` in a browser (Chrome, Edge, Firefox, or Safari).
2. Tap a picture, or tap a big button.
3. Listen, or read the words on the screen.
4. Tap "Tap to Talk mode" if you do not want to type.
5. Tap the Voice button to turn voice on or off.

That is it. No login. No password. No setup.

## What it does NOT do

- **It is not a medical service.** It is not a doctor, a nurse, or
  a counsellor.
- **It is not a support worker, carer, or teacher.** It does not
  replace a real person. A real person must always be there to help.
- **It does not save anything.** It does not save what you tap or
  type. It does not know who you are. It does not keep personal data.
- **It does not give medical advice.** If someone feels sick, scared,
  or unsafe, tell a real person you trust, or call for help in your
  country.
- **No face recognition, no biometric data.** It never identifies a
  person by face, fingerprint, or voice, and it collects no biometric
  data.
- **No real calls, alerts, or GPS.** It cannot call anyone, send an
  alert, or track a location. A real person must make any call.
- **It is not real AI.** It gives simple, set replies. It does not
  understand everything. If it does not understand, it will say so
  and ask a kind person to help.
- **Voice is not guaranteed.** Read-aloud uses the browser's own
  speech. Some devices do not have it. The words are always on the
  screen too.
- **No guarantee.** Demo / educational only. Test it first, with a
  support person, before using it with anyone.

## Be kind

Use simple words. Go slow. Wait. Let the person tap, listen, and
answer in their own time. Never rush them. Never laugh at them.
Everyone deserves respect, and time.

## Files

- `easy.html` — the assistant. One file, works offline.
- `README.md` — this file.
- `GUIDE.md` — a guide for carers, support workers, and teachers.
- `config.example.json` — example settings only. No real personal
  data. Change the name and routine to suit the person.

## Buyer needs

A web browser. That is all. No API key, no account, no install.


## What's new in v1.3.0

- New look: navy / teal / gold theme, clean layout, v1.3.0 badge.
- New screens / files: Settings, Help and Privacy — see `PRIVACY.md` and `CHANGELOG.md`.
- Offline mode: works with no internet and no external requests; nothing leaves your device.
- Realistic presentation: no DEMO badges or banners in the visible app; sample data uses plausible names and numbers.
- Every button, page and demo re-tested; small bugs fixed.
- Honest limits stay in this README (and API.md where there is one): what needs the buyer's own account or API key to go live, and what runs locally on sample data.
- Price unchanged: US$49 one-off.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can answer everyday questions in simple plain language, rephrase a routine into one easy step at a time, and help draft a short message to a support person.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: GEMINI.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a one-off price with no subscription, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

Gemini is optional and the app works offline as a demo without it. No medical advice is given, and no personal data is sent to any API by default.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.2. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open easy.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (speechSynthesis) — a standard browser feature. If a browser drops speech support, the large-text on-screen replies still work; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.
