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
| **Settings** | Tap the clock in the header: screen and sound, language, theme (light, dark, automatic), the intercom's tones (or that it's off), the voices the assistant recognises, the browser's settings, and the board (restart, shut down). |

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/home.png" width="32%" alt="Home"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/calendar.png" width="32%" alt="Calendar, week view"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/tasks.png" width="32%" alt="Tasks per person"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/meals.png" width="32%" alt="The week's meals"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/lists.png" width="32%" alt="The shopping list"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/music.png" width="32%" alt="Music"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/calendar_day.png" width="32%" alt="Calendar, day view with a mini month"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/calendar_month.png" width="32%" alt="Calendar, month view"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/calendar_agenda.png" width="32%" alt="Calendar, agenda view"></p>

**Adding and editing:** tap **+** or any item to open its window, with the on-screen keyboard where you type.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/event_new.png" width="32%" alt="A new calendar event"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/task_new.png" width="32%" alt="A new task"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/item_new.png" width="32%" alt="A new shopping list item"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/meal_edit.png" width="32%" alt="A planned dinner with its recipe: open the site or Cooking mode"></p>

**The house:** tap a room, the air conditioning, the weather or any value for its details.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/room.png" width="32%" alt="A room: lights, blinds, air conditioning, window"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/climate.png" width="32%" alt="All the air conditioners"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/forecast.png" width="32%" alt="The weather forecast"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/history.png" width="32%" alt="A value's history"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/house.png" width="32%" alt="House"></p>
<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/camera.png" width="32%" alt="A camera, with the others below"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/vacuum.png" width="32%" alt="A robot vacuum: map, rooms and cleaning options"></p>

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

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/cooking.png" width="32%" alt="Cooking mode, a step with a timer"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/bubbles.png" width="32%" alt="The browser and Cooking mode minimised to bubbles"></p>

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/cooking_ingredients.png" width="32%" alt="Cooking mode, ingredients for 4 people"></p>

## Messages

Messages for the family, left by voice ("leave a message for Ana: dinner is in the oven", or "… for everyone") or written by hand: *Write a message…* in Lists › Messages asks who it's for, the text, who it's from and whether it also goes to their phone.

- **In Lists › Messages:** who each one is for, who left it, when, and whether it has been seen. Each message is deleted after 7 days.
- **When the screen wakes:** while one is unseen, a modal opens. *Seen* marks it seen on every screen; *Later* closes it until the next wake.
- **Exceptions:** a doorbell ring comes first. The wake word shows the message in the Assistant instead.
- **Phones:** messages also go to the person's phone ([[Home Assistant integration]]).

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/message_new.png" width="32%" alt="Writing a new message"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/message_wake.png" width="32%" alt="An unseen message when the screen wakes"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/messages.png" width="32%" alt="Lists › Messages"></p>

## Browser

A web browser in a window: floating (drag and resize), modal or full screen. It has its own volume, favourites and recent pages. *Minimise* turns it into a bubble while the page and its sound go on.

- **Settings › Web browser › Browser settings:** the home page (favourites and search, Home Assistant, or an address of your own), the search engine (DuckDuckGo, Google, Bing or Ecosia) and how it opens by default. The browser always opens that way; the bar can still switch it.
- **⋮ menu:** *Add to a meal* puts the page in the meal plan with its link (the dish comes from the page title; it warns before replacing a planned meal), *Send to phone* sends it to a household member's phone, and *Home page*.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/browser.png" width="32%" alt="The browser in a floating window"></p>

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/browser_menu.png" width="32%" alt="The ⋮ menu"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/browser_add_meal.png" width="32%" alt="Adding the page to a meal"> <img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/browser_settings.png" width="32%" alt="Settings › Web browser"></p>

## The screen in Home Assistant

With MQTT set up, each screen appears as a device in Home Assistant:
- **Screen controls:** the screen as a light (on/off, brightness through DDC/CI), the theme and the volume.
- **Board controls:** Restart and Shut down buttons.
- **Vitals:** CPU and GPU load, CPU temperature, memory and disk use, thermal throttling and IP address.

<p align="center"><img src="https://github.com/jgvsaramago/bytehomedash/raw/main/docs/screenshots/settings.png" width="32%" alt="The screen's Settings"></p>
