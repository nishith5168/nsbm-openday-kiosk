# NSBM Open Day CV Robot Kiosk

An interactive computer-vision robot mascot for the NSBM Green University Open Day booth. It's a single HTML file that runs in the browser with Tailwind CSS (CDN), MediaPipe Tasks Vision 0.10.14 and Gemini 3.8 TTS.

## Features
- **Face tracking and proximity:** the robot's eyes follow visitors, and a proximity threshold switches it between states (IDLE → TRACKING → PROXIMITY_ENGAGED).
- **Hand-wave detection:** spots an open raised palm or a side-to-side wave, and the robot waves back.
- **Gesture copying:** 👍 ✌️ 🤟 ☝️, plus a reaction to 👎 (MediaPipe Gesture Recognizer).
- **Rock-paper-scissors:** hold a fist to start a game.
- **Groups:** greets groups by size and looks at whoever waved or gestured.
- **Voice:** Gemini 3.8 Flash TTS with lip sync. Every line is pre-generated and saved in the browser, and the browser voice is the fallback.
- **Robot sounds:** synthesized beeps and chirps.
- **Anti-spam rules:** speech locks, a 2.2 s post-speech gap, a 7.5 s wave cooldown and an 8.5 s greeting cooldown.
- **Staff stats page:** visitors, waves, games and busiest hour, with CSV export.

## Running it
Serve the folder over `localhost` or `https`, because browsers may block the camera on `file://`:

```bash
npx serve .
```

Open the page, then click **Start Camera & Voice**, or **Sim Mode** if no webcam is attached.

| Key | Action |
|---|---|
| `C` | Booth calibration: proximity threshold, voice/sound toggles, Gemini voice settings |
| `S` | Staff stats page |
| Sim Mode | Mouse = visitor, scroll = distance, click = wave, `1`–`4` = visitors, hold `T` `V` `I` `U` `D` = gestures, hold `F` = rock-paper-scissors |

## Gemini voice
Press `C`, paste a Gemini API key and press **Generate lines**. The key stays in that browser's local storage and is never stored in this repository. Restrict the key to the Generative Language API and set a budget alert.

## Files
- `index.html`: the whole app. It also contains a smaller built-in copy of the campus photo.
- `image_e262e6.jpg`: the campus background photo.
