The screen can be a voice assistant. You talk to it with a wake word and the conversation shows on screen as **Nabu**, the Assistente. It needs a **reSpeaker XVF3800** plugged in by USB.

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
| "receitas de bacalhau", "aspiradores até 300 €" | `show_web_results` | Web pages as cards (picture, rating, price, time…). |
| "abre a segunda" | `open_result` | That page opens in the browser. |
| "envia-me a segunda" | `send_to_phone` | The page goes to the speaker's (or a named person's) phone. |
| "põe a terceira no jantar de quinta", "planeia os próximos dois dias" | `plan_meals`, `get_meal_plan` | The meals go in Refeições. It asks before replacing a planned meal. |
| "põe na lista de compras o que falta" | `get_meal_ingredients` | The ingredients of the planned recipes; Assist adds them to the list. |
| "lê-me a receita passo a passo", "próximo passo" | `show_recipe`, `kitchen_mode` | [Modo cozinha](Using-the-screen#modo-cozinha). |
| "marca dentista quinta às 15h" | `create_calendar_event` | In the speaker's (or a named person's) own calendar. |
| "o que há para fazer hoje?", "já tirei o lixo" | `get_chores`, `add_chore`, `complete_chore` | The screens' Tarefas. |
| "deixa um recado à Ana: …", "visto" | `leave_message`, `mark_messages_seen` | [Recados](Using-the-screen#recados), also sent to the person's phone. |
| "quem tocou hoje?" | `get_doorbell_calls` | The doorbell calls the screens saw. |
| "mostra o calendário", "mostra a câmara da porta" | `show_on_screen` | Opens that page. |

What each tool did shows as a row under the answer. Events and tasks get *Desfazer*, a meal that would be replaced gets *Sim / Não*, sent pages get *Outra pessoa* and doorbell calls get *Ver histórico*.

Nothing triggered by voice unlocks, opens or buys anything.

## Who is speaking (speaker identification)

The assistant can recognise household members by voice, locally on the board, so "o meu calendário" means the speaker's own.

- **Recognition:** NVIDIA TitaNet-small runs on the CPU, in about 0.1 s per request. Only voice prints are stored, never recordings.
- **Registering voices:** on the screen, go to *Definições → Assistente de voz → Vozes reconhecidas*. Each person reads five phrases. This also fills in their voice id in the panel's *Pessoas*.
- **Personal data:** set each person's personal calendar and to-do list in the panel, and expose them to Assist.
- **On screen:** the Assistente shows who it recognised.

It's a convenience, not a password: voice never unlocks, disarms or reveals anything sensitive, and an unrecognised voice gets generic answers.
