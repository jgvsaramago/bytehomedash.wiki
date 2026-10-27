The screen can be a voice assistant. You talk to it with a wake word and the conversation shows on screen as **Nabu**, the Assistant. It needs a **reSpeaker XVF3800** plugged in by USB.

## How it works

- **[Linux Voice Assistant](https://github.com/jgvsaramago/linux-voice-assistant)** runs on the board as a separate service (`linux-voice-assistant.service`). It listens for the wake word and talks to Home Assistant as an ESPHome voice satellite. ByteHomeDash builds it from a fork: upstream plus a few fixes and speaker identification, documented there in `BYTEHOMEDASH.md`.
- **Home Assistant** runs the Assist pipeline: speech-to-text, the conversation agent and text-to-speech.
- **The app** follows the satellite and shows the conversation. It shows the answer as it's spoken, rows for the devices the agent acted on and the results of its tools.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/assistant.png" width="32%" alt="The Assistant: it recognised Ana and shows the lights and music it acted on"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/assistant_listening.png" width="32%" alt="Listening after the wake word"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/assistant_results.png" width="32%" alt="An answer with a row for each thing its tools did: an event with Undo, a meal to replace, items added, a message, a page sent"></p>

## Set up

1. **Plug the reSpeaker into a USB port** on the board, then run the setup (again, if the board is already set up): connect to the board ([[Installation]], step 3) and run `cd ~/src/bytehomedash/device && sudo sh setup.sh`. Near the end it prints `voice assistant on` and the address to use in the next step.
2. **Add it to Home Assistant:** *Settings → Devices & services → Add integration → ESPHome*, with the screen's IP address and port **6053**. Home Assistant may also offer it as discovered.
3. **Choose its Assist pipeline** on the new device's page in Home Assistant.
4. **Give the agent the ByteHomeDash tools.** This step matters: without it the assistant can control your devices, but it can't plan meals, open Cooking mode, show web results as cards, leave messages, use each person's own calendar or know who is speaking. See [Turn on the agent tools](#turn-on-the-agent-tools) below.

### What the setup does with the reSpeaker

The reSpeaker isn't picked up by itself when you plug it in: the setup looks for it, and sets everything up when it finds it.

- **Microphone:** the reSpeaker's processed voice channel (echo-cancelled, so the screen hears you over its own sound) becomes the board's microphone, named "reSpeaker Voice".
- **Speaker:** the reSpeaker's speaker output becomes the default for **all** the screen's sound: the assistant's answers, the doorbell, music and the browser.
- **Volume:** it turns the reSpeaker's own hardware volume to the maximum (it starts quiet) and saves it, so it survives restarts and unplugging.
- **Voice assistant:** it switches the voice assistant on. It's always installed, but stays off without a reSpeaker.

Without a reSpeaker, sound plays through the monitor over HDMI. If you plug one in later, or swap it for another one, run the setup again.

## Agent tools (ByteHomeDash LLM API)

With an LLM conversation agent, the integration adds tools for what Home Assistant's own Assist can't do. Speaker identification goes through them too: the agent learns who is speaking, with their calendar and to-do list, only when these tools are on.

### Turn on the agent tools

You need an **LLM conversation agent**, from an AI integration such as OpenAI, Anthropic, Google Gemini or Ollama. Home Assistant's built-in agent can't use tools.

1. **Open the agent's options:** *Settings → Devices & services*, open your AI integration and click the ⚙ (configure) button next to the conversation agent.
2. **Under *Control Home Assistant*, select both Assist and ByteHomeDash.** Assist controls your devices and lists; ByteHomeDash adds the tools below. Click **Submit**.
3. **For web results as cards,** also turn on the agent's web search in the same options, if your AI integration has one.
4. **Use this agent in the screen's pipeline:** *Settings → Voice assistants*, open the pipeline you chose for the screen and set its *Conversation agent* to this agent.
5. **For "my calendar" and "my list",** set each person's personal calendar and to-do list in the ByteHomeDash panel (*People*), and expose them to Assist (*Settings → Voice assistants → Expose*).

To check: ask the screen *"show the calendar"*. If the Calendar page opens, the tools are on.

| Ask for… | Tool | On the screen |
|---|---|---|
| "cod recipes", "vacuums under 300 €" | `show_web_results` | Web pages as cards (picture, rating, price, time…). |
| "open the second one" | `open_result` | That page opens in the browser. |
| "send me the second one" | `send_to_phone` | The page goes to the speaker's (or a named person's) phone. |
| "put the third one on Thursday's dinner", "plan the next two days" | `plan_meals`, `get_meal_plan` | The meals go in Meals. It asks before replacing a planned meal. |
| "add what's missing to the shopping list" | `get_meal_ingredients` | The ingredients of the planned recipes; Assist adds them to the list. |
| "read me the recipe step by step", "next step" | `show_recipe`, `kitchen_mode` | [Cooking mode](Using-the-screen#cooking-mode). |
| "book the dentist on Thursday at 3 pm" | `create_calendar_event` | In the speaker's (or a named person's) own calendar. |
| "what's there to do today?", "I took out the rubbish" | `get_chores`, `add_chore`, `complete_chore` | The screens' Tasks. |
| "leave a message for Ana: …", "seen" | `leave_message`, `mark_messages_seen` | [Messages](Using-the-screen#messages), also sent to the person's phone. |
| "who rang today?" | `get_doorbell_calls` | The doorbell calls the screens saw. |
| "show the calendar", "show the door camera" | `show_on_screen` | Opens that page. |

What each tool did shows as a row under the answer. Events and tasks get *Undo*, a meal that would be replaced gets *Yes / No*, sent pages get *Someone else* and doorbell calls get *See history*.

None of the ByteHomeDash tools unlocks, opens or buys anything.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/assistant_phone_chooser.png" width="32%" alt=""Who should I send it to?" when the voice wasn't recognised"></p>

## Who is speaking (speaker identification)

The assistant can recognise household members by voice, locally on the board, so "my calendar" means the speaker's own.

- **Recognition:** NVIDIA TitaNet-small runs on the CPU, in about 0.1 s per request. Only voice prints are stored, never recordings.
- **Registering voices:** on the screen, go to *Settings → Voice assistant → Recognised voices*. Each person reads five phrases. This also fills in their voice id in the panel's *People*.
- **Personal data:** set each person's personal calendar and to-do list in the panel, and expose them to Assist.
- **On screen:** the Assistant shows who it recognised.

Recognition is a convenience, not a password. The agent is told it's a similarity match and never to use it to unlock, open, disarm or buy anything, or to reveal anything sensitive; with an unrecognised voice, it's told not to guess who it is or use anyone's personal data.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/voice_enrol.png" width="32%" alt="Registering a voice: reading a phrase while it records"></p>

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/voices.png" width="32%" alt="Settings › Recognised voices"></p>
