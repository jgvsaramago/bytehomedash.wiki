The screen can be a voice assistant. You talk to it with a wake word and the conversation shows on screen as **Nabu**, the Assistant. It needs a **reSpeaker XVF3800** plugged in by USB.

## How it works

- **[Linux Voice Assistant](https://github.com/jgvsaramago/linux-voice-assistant)** runs on the board as a separate service (`linux-voice-assistant.service`). It listens for the wake word and talks to Home Assistant as an ESPHome voice satellite. ByteHomeDash builds it from a fork: upstream plus a few fixes and speaker identification, documented there in `BYTEHOMEDASH.md`.
- **Home Assistant** runs the Assist pipeline: speech-to-text, the conversation agent and text-to-speech.
- **The app** follows the satellite and shows the conversation. It shows the answer as it's spoken, rows for the devices the agent acted on and the results of its tools.

## Set up

1. Plug in the reSpeaker and run `setup.sh` again. It installs and enables the voice assistant only when the reSpeaker is present.
2. In Home Assistant: *Settings → Devices & services → Add integration → ESPHome*, with the screen's IP and port **6053**. Home Assistant may also discover it.
3. Choose the satellite's Assist pipeline in its device page.

## Agent tools (ByteHomeDash LLM API)

With an LLM conversation agent, the integration adds tools for what Home Assistant's own Assist can't do. Enable them in the agent's options: under *Control Home Assistant*, select **ByteHomeDash** next to Assist. For web results, also turn on the agent's web search.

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

## Who is speaking (speaker identification)

The assistant can recognise household members by voice, locally on the board, so "my calendar" means the speaker's own.

- **Recognition:** NVIDIA TitaNet-small runs on the CPU, in about 0.1 s per request. Only voice prints are stored, never recordings.
- **Registering voices:** on the screen, go to *Settings → Voice assistant → Recognised voices*. Each person reads five phrases. This also fills in their voice id in the panel's *People*.
- **Personal data:** set each person's personal calendar and to-do list in the panel, and expose them to Assist.
- **On screen:** the Assistant shows who it recognised.

Recognition is a convenience, not a password. The agent is told it's a similarity match and never to use it to unlock, open, disarm or buy anything, or to reveal anything sensitive; with an unrecognised voice, it's told not to guess who it is or use anyone's personal data.
