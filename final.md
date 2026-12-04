# Final summary: AirMate

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook and the database file in this repo.

## 1. Summary

- **What it does:** A chat assistant for a sample airline. It answers ticket price questions, gives discounts, books flights, shows a picture of the city, speaks the answer, and translates the chat.
- **Key method:** Tool calling. The language model can ask my code to run a function (for example "get the price for Paris"). My code runs it and gives the result back to the model.
- **Models:** `gpt-4o-mini` (chat, tools, translation), `dall-e-3` (city picture), `tts-1` (voice).
- **Data:** Sample prices and discounts for 98 cities in Python dictionaries. Bookings go into a SQLite database (`flight_bookings.db`).
- **This is the larger version** of my [Flight-AI-Assistant](https://github.com/AsutoshaNanda/Flight-AI-Assistant).

## Words used in this file

| Word | Meaning |
|---|---|
| **Tool calling** | The model does not answer directly. It returns the name of a function and its inputs. My code runs the function and sends the result back. |
| **Tool description** | A JSON text that tells the model each tool's name, purpose, and inputs. |
| **SQLite** | A small database that lives in 1 file. |
| **Multimodal output** | Output in more than 1 form: text, picture, and voice. |

## 2. Final algorithm and model

| Part | How it works |
|---|---|
| Chat | `gpt-4o-mini` with a short system prompt (answer in 1 sentence, be accurate, say so if you do not know). |
| Tools | 3 tools: get the ticket price, get the discounted price, and book a flight. |
| Booking | Saves the destination, date, seat type, passenger number and type, and fare type into SQLite. |
| Picture | `dall-e-3` makes a picture of the destination city. |
| Voice | `tts-1` reads the answer aloud. |
| Translation | A second `gpt-4o-mini` call translates the answer into the language that the user types. |

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A chat message, and optionally a target language. |
| **Output** | A text answer, a spoken answer, a city picture, a translated answer, and a saved booking when the user books. |

**1 real example: how the assistant picks an action.**

- **State it reads:** The system prompt, the chat history, the new message, and the 3 tool descriptions.
- **Actions it can take:** Answer in text, or call 1 or more tools: `get_ticket_prices(destination_city)`, `get_discounted_ticket_prices(destination_city)`, or the booking tool (6 required fields).
- **Example:** The user asks "How much is a ticket to Paris?".
  1. `gpt-4o-mini` does not answer. It returns `finish_reason = "tool_calls"` with `get_ticket_prices(destination_city="Paris")`.
  2. My code changes the name to lower case and looks it up: `"paris": "$671"`.
  3. My code sends "$671" back. The model answers in 1 sentence, for example "A return ticket to Paris costs $671."
  4. Because a tool ran for Paris, `dall-e-3` draws Paris, and `tts-1` speaks the answer.
- With the discount tool, the same steps return the Paris discount (13%).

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

## 6. How I checked the app

- **Manual chats:** Price, discount, and booking questions in the app. The saved `flight_bookings.db` file holds 4 bookings from these test runs.
- **Weak points (from the code):**
  - The code handles only 1 round of tool calls. If the model wants a 2nd tool after the 1st result, that request is not run.
  - The city picture is made only when a tool runs.
- **Not measured:** No test set of questions, so the share of correct answers and correct tool choices is unknown.

## 7. What I tried

| What I tried | What it is | Result | What I learned |
|---|---|---|---|
| 1 price tool | The first version ([Flight-AI-Assistant](https://github.com/AsutoshaNanda/Flight-AI-Assistant)) | Works | Tool calling is the base. |
| 3 tools with booking | Price, discount, and a booking tool that writes to SQLite | Works, bookings saved | Tools can change data, not only read it. |
| Picture and voice | `dall-e-3` and `tts-1` output | Works | Multimodal output makes the demo clearer. |
| Translation panel | A second, small model call | Works | A small call is enough for translation. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| The model must not guess prices. | It must call the price tool. The system prompt says to admit when it does not know. |
| City names arrive in different cases. | Change the name to lower case before the lookup. |
| A booking needs many details. | The booking tool lists 6 required fields, so the model asks for the missing ones. |
| Prices are fixed sample values, not live data. | Not fixed. A real airline API is the next step. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Data | The sample prices are in the notebook. The bookings database is in the repo. |
| Models | No temperature and no seed are set, so the answer text can change between runs. The tool results do not change. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| Tests | No tests. |
| How to run | Put `OPENAI_API_KEY` in a `.env` file and run [Ultimate Flight AI Assistant.ipynb](Ultimate%20Flight%20AI%20Assistant.ipynb). |

## 10. Impact and results

| Result | Value | Source |
|---|---|---|
| Cities with prices | 98 | [Ultimate Flight AI Assistant.ipynb](Ultimate%20Flight%20AI%20Assistant.ipynb) |
| Tools | 3 (price, discount, booking) | Same notebook |

## 11. Lessons learned

- Tool calling keeps facts in my code, not in the model.
- Describe each tool's inputs clearly. Mark the required ones.
- Keep data changes (bookings) in a real database.
- Loop until the model stops asking for tools, so 2-step requests work.
