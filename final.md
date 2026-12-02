# Final summary: AirMate (AI Flight Assistant)

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook and the database file in this repo.

## 1. Summary

- **What it does:** A chat assistant for a sample airline. It answers ticket price questions, gives discounts, books flights, shows a picture of the city, speaks the answer, and translates the chat.
- **Key method:** Tool calling. The language model can ask my code to run a function (for example "get the price for Paris"). My code runs it and gives the result back to the model.
- **Models:** `gpt-4o-mini` (chat, tools, translation), `dall-e-3` (city picture), `tts-1` (voice).
- **Data:** Sample prices and discounts for 98 cities in Python dictionaries. Bookings go into a SQLite database (`flight_bookings.db`).
- **This is the larger version** of my [Flight-AI-Assistant](https://github.com/AsutoshaNanda/Flight-AI-Assistant).

## 2. Final algorithm and model

| Part | How it works |
|---|---|
| Chat | `gpt-4o-mini` with a short system prompt (answer in 1 sentence, be accurate, say so if you do not know). |
| Tools | 3 tools: get ticket price, get discounted price, book a flight. Each tool has a JSON description with its parameters. |
| Booking | Saves destination, date, seat type, passenger number and type, and fare type into SQLite. |
| Picture | `dall-e-3` makes a picture of the destination city. |
| Voice | `tts-1` reads the answer aloud. |
| Translation | A second `gpt-4o-mini` call translates the answer into the language that the user types. |

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A chat message, and optionally a target language. |
| **Output** | A text answer, a spoken answer, a city picture, a translated answer, and a saved booking when the user books. |

## 4. Libraries and frameworks

- Python, OpenAI SDK (chat, tools, images, speech)
- SQLite (`sqlite3`), pydub (plays the audio), Pillow (shows the picture)
- pycountry (checks the language name), Gradio `Blocks` (web page)

## 5. Pipeline

1. The user sends a message.
2. `gpt-4o-mini` reads it with the tool list.
3. If the model asks for a tool, my code runs the tool and sends the result back.
4. The model writes the final answer.
5. The app makes the city picture and the voice, and shows everything.
6. On "Translate", a second call translates the answer.

## 6. What I tried

| What I tried | Result | What it taught me |
|---|---|---|
| 1 price tool ([Flight-AI-Assistant](https://github.com/AsutoshaNanda/Flight-AI-Assistant)) | Works | Tool calling is the base. |
| 3 tools including booking with SQLite | Works, bookings saved | Tools can change data, not only read it. |
| Picture and voice output | Works | Multimodal output makes the demo clearer. |
| Translation panel | Works | A second, small call is enough for translation. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| The model must not guess prices. | It must call the price tool. The system prompt says to admit when it does not know. |
| City names arrive in different cases. | Change the name to lower case before the lookup. |
| A booking needs many details. | The booking tool lists 6 required fields, so the model asks for missing ones. |
| Prices are fixed sample values, not live data. | Not fixed. A real airline API is the next step. |

## 8. My own contribution

All commits in this repo are mine. The prices and discounts are sample data in the notebook, not live airline data.

## 9. Impact and results

| Result | Value | Source |
|---|---|---|
| Cities with prices | 98 | [Ultimate Flight AI Assistant.ipynb](Ultimate%20Flight%20AI%20Assistant.ipynb) |
| Users or accuracy | Not measured | - |

## 10. Lessons learned

- Tool calling keeps facts in my code, not in the model.
- Describe each tool's parameters clearly. Mark the required ones.
- Keep data changes (bookings) in a real database.
