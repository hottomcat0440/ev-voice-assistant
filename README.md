# EV Voice Assistant

Open `index.html` in **Chrome** or **Microsoft Edge**, click **Start listening**, and allow microphone access. Then say:

> Hey Evie, what time is it?

You can change the wake name in the Assistant Core panel. The page uses your browser's built-in speech recognition and speech synthesis; it does not record audio or require an account.

Evie prioritizes a warm feminine English system voice—especially “Natural” voices such as Jenny, Aria, or Ava when available—and uses a softer, slower, brighter speaking style. The exact voice depends on which voices your device has installed.

Current local-assistant commands include time, date, help, introductions, and web search (for example: “Hey Neura, search for Toronto weather”). Any other spoken question is acknowledged and logged as a local-mode request. A production AI version would add a small private backend that calls an LLM provider, keeping API credentials out of the browser.
