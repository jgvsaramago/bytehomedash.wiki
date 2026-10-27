The interface is in English and Portuguese. It follows Home Assistant's language unless you choose one in *Settings › Screen and sound › Language*. More languages are welcome: see [CONTRIBUTING.md](https://github.com/jgvsaramago/bytehomedash/blob/main/CONTRIBUTING.md). The nav bar at the bottom switches pages; the round button at its right opens the Assistant.

## Pages

| Page | What's there |
|---|---|
| **Home** | The house at a glance (climate, energy, cars, locks), this week's calendar, and today's tasks, meals and shopping list. |
| **Calendar** | Day, week, month and agenda views of the household's calendars, each person in their colour. New events go in the person's own calendar. |
| **Tasks** | Household tasks per person, once or repeating on weekdays, ticked off per day. |
| **Meals** | The week's meal plan (breakfast, lunch, dinner, at home, out or delivered). A meal planned from a recipe shows a **Recipe** tag; its window offers *Open the site* and *Cooking mode*. |
| **Lists** | The to-do lists you chose (such as Shopping), plus [Messages](#messages). |
| **House** | Rooms, climate, energy, cars, vacuums, cameras, scenes, locks and the intercom history. |
| **Music** | Music Assistant: what's playing, speakers and the library. |
| **Settings** | Tap the clock in the header: screen and sound, theme (light, dark, automatic), doorbell tones, the voices the assistant recognises. |

## Assistant (Nabu)

The Assistant opens with the wake word or the nav bar button. You can also type to it.

- **Answers:** the answer appears as it's spoken. When the agent searches the web, a note says so, and placeholder cards show until the results arrive.
- **Devices:** rows for the devices the agent acted on, which you can switch from there.
- **Tool results:** a row for each thing its tools did, such as an event made, a task, meals planned or items added to the shopping list. See [[Voice assistant]].
- **Web cards:** web results show as a row of cards. Tap a card to open it; the phone button sends it to a phone.
- **Who is speaking:** shown at the top when the assistant recognises the voice.

## Cooking mode

A recipe one step at a time, large enough to read from across the kitchen. Open it by voice ("read me Monday's recipe step by step") or from a planned meal in Meals.

- **Navigation:** big *Previous* / *Next* buttons, or by voice: "next step", "repeat", "go back", "ingredients".
- **Timers:** a step that mentions minutes offers a timer. It keeps counting on other steps and while minimised, and chimes when it ends.
- **Ingredients:** tap to tick them off. Change the number of people and the quantities follow.
- **All steps:** long recipes get an *All steps* sheet.
- **Minimise (–):** the recipe becomes a bubble with the next timer. Tap the bubble to come back; drag it anywhere, and it springs to the nearest edge.
- **Leaving mid-recipe:** asks first, offering to minimise instead. The screen stays on while a recipe is open.

## Messages

Messages left by voice ("leave a message for Ana: dinner is in the oven", or "… for everyone").

- **In Lists › Messages:** who each one is for, who left it, when, and whether it has been seen. Each message is deleted after 7 days.
- **When the screen wakes:** while one is unseen, a modal opens. *Visto* marks it seen on every screen; *Mais tarde* closes it until the next wake.
- **Exceptions:** a doorbell ring comes first. The wake word shows the message in the Assistant instead.
- **Phones:** recados also go to the person's phone ([[Home Assistant integration]]).

## Browser

A web browser in a window: floating (drag and resize), modal or full screen. It has its own volume, favourites and recent pages. *Minimise* turns it into a bubble while the page and its sound go on.

## The screen in Home Assistant

With MQTT set up, each screen appears as a device in Home Assistant:
- **Screen controls:** the screen as a light (on/off, brightness through DDC/CI), the theme and the volume.
- **Board controls:** Restart and Shut down buttons.
- **Vitals:** CPU and GPU load, CPU temperature, memory and disk use, thermal throttling and IP address.
