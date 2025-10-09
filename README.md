
# AirMate — Ultimate Flight AI Assistant (High-level README)

This repository contains "AirMate", a demonstration Jupyter Notebook (Ultimate Flight AI Assistant.ipynb) that implements a multimodal airline assistant prototype using multiple LLM APIs, a small set of programmatic "tools" (for prices, discounts, flight listings, and booking), a basic SQLite booking store, image and TTS generation, and a Gradio UI front end.

Below is a high-level README that mirrors the notebook's internal "Section X" organization, explains the purpose of each piece of code, and gives usage and setup guidance.

---

## Repository Contents

- LICENSE — MIT License.
- README.md — (this file).
- Ultimate Flight AI Assistant.ipynb — The main notebook containing all code, organized into sections.
  - The notebook is already separated into sections in the order used below.

---

## Quick Overview

AirMate is organized so a large language model (LLM) can call deterministic helper functions (tools) to fetch ticket prices, discounted prices, flight options, and save confirmed bookings. It provides:

- Tool definitions compatible with LLM tool-calling (name, description, JSON schema).
- In-memory and deterministic example data (ticket prices, discount percentages, generated flight listings).
- A small booking persistence layer using SQLite.
- Image generation (via OpenAI image model) to create travel-themed art for a requested city.
- Text-to-speech (TTS) to speak assistant responses.
- A translation helper that uses the assistant to translate conversation text to another language.
- A Gradio UI to interact with the assistant, show images, and request translations.

---

## Environment & Dependencies

Environment variables (expected):
- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `GOOGLE_API_KEY` (used to configure google.generativeai in the notebook)

Important Python libraries used in the notebook:
- gradio
- requests
- beautifulsoup4 (bs4)
- python-dotenv
- anthropic
- openai (OpenAI client in the notebook uses a wrapper named `OpenAI` imported from openai)
- google.generativeai
- pillow (PIL)
- pydub
- sqlite3 (standard lib)
- pycountry
- others used in example code: base64, json, random, datetime, io, string

Suggested install:
- Create virtualenv, then `pip install -r requirements.txt` — (you may create a requirements file from the imports above).
- Make sure you have ffmpeg installed on your system for pydub (audio input/output).

Security note:
- Never store API keys in source control. Use a .env file or your environment manager to provide keys.

---

## How to Run

Two ways:
1. Open and run `Ultimate Flight AI Assistant.ipynb` in Jupyter / Colab. Ensure environment variables are set and required libraries installed.
2. Convert the notebook to a Python script, fix interactive notebook display calls, and run the script (the Gradio app will launch on `http://127.0.0.1:7869` by default).

---

## Notebook Structure — Section-by-Section Explanation

The notebook is intentionally structured into sections. Below each section title, you'll find a description of its purpose and the important variables/functions it defines.

### Section 1 : Set Up & Libraries Import
Purpose:
- Import all libraries and initialize API clients and the assistant system message.

Important items:
- Imports: gradio, os, random, requests, json, BeautifulSoup, dotenv, IPython.display utilities, anthropic, OpenAI (wrapper), google.generativeai.
- Loads environment variables via `load_dotenv()`.
- Checks and prints whether keys exist and shows their prefixes (not the full keys).
- Initializes API wrappers:
  - `openai = OpenAI()` — wrapper for OpenAI endpoints used here (chat + images + audio).
  - `claude = anthropic.Anthropic()` — Anthropics client (not deeply used beyond existence).
  - `google.generativeai.configure()` — quick configuration to use Google APIs if needed.
- `system_message` — defines the assistant persona:
  - "You are a helpful AI assistant for an airline. Provide short, courteous answers, no more than 1 sentence. Always be accurate. If you don't know the answer, say so."

Notes:
- The system prompt enforces short, accurate replies — adapt if you need more verbose behavior.

### Section 2 : Defining Functions (Data & Tooling)
Purpose:
- Provide deterministic example datasets (ticket prices, discounts) and synthetic flight listings.
- Implement helper functions used as tools for the LLM.

Key data:
- `ticket_prices` — mapping of city (lowercase) to base price string (e.g. "$363").
- `discount_ticket_prices` — mapping of city to discount percentage strings (e.g. "12%").

Synthetic flight generation:
- A list `cities` contains supported cities.
- `airlines`, `time_minutes`, `time_notations`, `gates_notations` — used to build synthetic flights.
- `get_flights` — dictionary keyed by city, containing `flights_per_city = 100` synthetic flights.
  - Flight entries: {'flight_number', 'departure_time', 'gate'}.

Helper functions (tools):
- `get_ticket_prices(destination_city)` — returns the base price string for a city or 'Unknown'.
- `get_discounted_ticket_prices(destination_city)` — returns a formatted discounted price message. It:
  - Strips `$` and `%`, calculates the discounted integer price, returns "Discounted price for {city} is ${price}" or 'Unknown'.
- `get_flight_tickets(destination_city)` — returns a list of flight dicts for the city (including a randomly chosen availability value 'Available' / 'Not Available').

Tool descriptors (JSON schemas for LLM tool calls):
- `price_function` — JSON schema describing `get_ticket_prices`.
- `discount_function` — JSON schema describing `get_discounted_ticket_prices`.
- `booking_function` — JSON schema describing `get_flight_tickets` with additional booking-oriented parameters (departure_date, seat_type, passenger_number, etc).

Tools list:
- `tools = [price_function, discount_function, booking_function]` — used by the chat LLM call to enable tool-calling.

Notes:
- The tool descriptors follow JSON schema format so an LLM that supports tool-calling can build correct function-call arguments.

### Section 3 : Define Artist and Talker (Multimodal)
Purpose:
- Add multimodal helpers: an image generator (artist) and text-to-speech (talker).

Key functions:
- `artist(cities)`:
  - Calls `openai.images.generate` (model 'dall-e-3' in the notebook) with a prompt to create a travel/pop-art image for a city.
  - Requests 'b64_json' response, decodes base64, and returns a PIL Image object.
- `talker(message)`:
  - Uses `openai.audio.speech.create` (model 'tts-1' and voice 'alloy') to produce TTS audio for assistant responses.
  - Wraps response content in a BytesIO and plays it with pydub (AudioSegment + play).

Notes:
- Image and audio calls require corresponding model access/quotas and can be time-consuming.
- The notebook decodes the b64 JSON for images and plays audio locally.

### Section 4 : Saving in SQLite Database (Bookings)
Purpose:
- Persist confirmed bookings in a local SQLite database `flight_bookings.db`.

Key functions:
- `book_flight(...)`:
  - Ensures a `bookings` table exists with columns: booking_id, pnr, passenger_name, destination_city, flight_number, ticket_price, seat_type, passenger_type, fare_type, date_of_travel, num_passengers.
  - Generates a PNR: random 8-character alphanumeric string.
  - Inserts one row per passenger name supplied.
  - Returns the generated PNR.
- `confirm_and_save_booking(...)`:
  - A wrapper used as a tool that:
    - Calls `get_ticket_prices` to fetch price (for storing with the booking).
    - Calls `book_flight` to write to SQLite and returns a structured success dict containing the PNR and booking summary.
  - This tool must be called only after the user explicitly confirms booking intent.

Tool descriptor:
- `confirm_booking_function` — JSON schema describing parameters for `confirm_and_save_booking`.
- The `tools` list is appended with `confirm_booking_function`.

Notes:
- `book_flight` uses `passenger_names` to insert multiple rows (one per passenger).
- The SQLite file will be created in the working directory.

### Section 5 : Define Chat Function
Purpose:
- Define a chat wrapper that sends conversation history + system message to the LLM, handles tool-calls returned by the LLM, and integrates multimodal responses.

Key components:
- `chat(message, history)`:
  - Constructs `messages` with the system message, conversation history (pairs of human and assistant), and the new user message.
  - Calls the LLM via `openai.chat.completions.create(...)` using `gpt-4o-mini` in the notebook and provides `tools` for tool-calling.
  - If the response indicates `finish_reason == 'tool_calls'`, it extracts the tool calls, runs `handle_all_tools(message)` (described below) which executes the actual Python functions for the tool calls, and produces tool outputs into the message stream for a second LLM call to produce a final assistant reply.
  - On the final assistant reply, `talker(result)` is called to speak it, and optionally `artist(cities)` generates an image for the conversation (if tool calls were made that include city names).
  - Returns `(result, image)` — assistant text and a PIL image or None.

- `handle_all_tools(message)`:
  - Iterates the tool calls within the LLM message (message.tool_calls).
  - For each tool call:
    - Parses JSON arguments, extracts `destination_city` and function name.
    - Executes the corresponding Python function in the notebook:
      - `get_ticket_prices`, `get_discounted_ticket_prices`, `get_flight_tickets`.
      - For `get_flight_tickets`, it also stores `last_booking_request` to allow a later "confirm booking" tool call to use the last requested booking parameters.
      - For `confirm_and_save_booking`, it uses `last_booking_request` values plus provided arguments (e.g., flight number and passenger names) to call `confirm_and_save_booking`.
    - Packages the results into a `response` list of dicts with role 'tool' and JSON content. Also accumulates `cities` for image generation.
  - Returns `(response, cities)` used by the chat function.

Notes:
- The notebook assumes the LLM will call these tools using the provided tool schemas. The `handle_all_tools` maps those tool calls into local deterministic functions.

### Section 6 : Define the Translation function
Purpose:
- Provide a translation pipeline that:
  - Calls `chat(...)` to generate a short assistant response for the current conversation.
  - Builds a "system prompt" for a dedicated translation assistant LLM instruction.
  - Sends the assistant's response text to the translation LLM and requests the translated text only (no notes or extra text).
  - Uses `pycountry` to validate target language names/codes.

Key functions:
- `valid_language(lang)` — uses pycountry to check if the target language exists (name, alpha2, or alpha3).
- `user_prompt_for(message, history, target_language)` — composes the user prompt passed to the translation LLM to translate the assistant's prior response text.
- `translate(message, history, target_language)` — calls the LLM with `system_prompt` instructing the assistant to "return only the translated text" and returns the result.

Notes:
- Translation is designed to be an extra layer that takes the assistant's content and translates it cleanly into a requested language.

### Section 7 : Gradio (Front-end)
Purpose:
- Build an interactive Gradio UI for conversations, images, and translation.

UI elements:
- Chatbox (gr.Chatbot) — shows conversation history.
- Entry textbox — user inputs message.
- Image output — displays generated travel image when relevant.
- Translation column:
  - Translate output (gr.Chatbot).
  - Translate language textbox.
  - Translate button.
- A Clear button.

UI behavior:
- `do_entry(message, history)` — on user submit:
  - Calls `chat(message, history)` to produce assistant response and image.
  - Returns updated history and image for display.
- `do_clear()` — clears chat and image outputs.
- `do_translate(message, history, target_language)` — builds full conversation text and calls `translate(...)` to get a translation; validates language using `valid_language`.

Notes and warnings:
- Gradio Chatbot in the notebook may issue a deprecation warning about using tuples; newer gradio versions favor messages format.
- Audio/TTS and image generation may produce warnings/ffmpeg logs depending on pydub/ffmpeg availability.
- When running locally, the notebook launches Gradio at `http://127.0.0.1:7869`. Use `share=True` in `ui.launch()` to create a public link.

---

## Data Flow Example (high level)

1. User: "How much is a ticket to Moscow?"
2. Notebook `chat()` sends the user message to the LLM + tools.
3. LLM decides to call `get_ticket_prices` tool with {"destination_city":"Moscow"}.
4. LLM returns a tool-call response. `chat()` catches `finish_reason == 'tool_calls'`.
5. `handle_all_tools` executes `get_ticket_prices("Moscow")` and returns a tool response.
6. `chat()` appends tool output to message history and re-calls the LLM to produce the final assistant message.
7. Assistant speaks the final message using `talker()`. If tool calls referenced a city, `artist()` can be used to generate a travel image for display.

If the user asks to book:
- The LLM can call `get_flight_tickets` first and then later `confirm_and_save_booking` once the user confirms.
- `confirm_and_save_booking` writes the booking to SQLite and returns a PNR.

---

## Notes for Developers

- This notebook is a prototype/demo. Many aspects should be hardened before production:
  - Validate user input strongly (dates, passenger counts, city names).
  - Use proper booking APIs for real flight data and payments.
  - Secure API keys and rate-limit calls.
  - Add extensive error handling and retries for network calls.
  - Use a persistent database server for production-grade bookings, not a local SQLite file shared across processes.
  - Avoid playing TTS audio in server environments where playback is not available; instead return audio content for the client to play.

- The "tools" are implemented as Python functions and described with JSON schema for LLM tool-calling. If you swap to a different LLM SDK, adapt the tool descriptor format appropriately.

- The assistant system message intentionally limits answers to "no more than 1 sentence" — change it if you want more detailed responses.

---

## Potential Improvements / TODOs

- Replace synthetic flight generation with real inventory / API feed.
- Add user authentication and booking retrieval by PNR.
- Add unit tests for tool functions and DB writes.
- Add rate limiting and async support for model calls.
- Add support for more robust audio streaming (rather than local pydub playback).
- Add a separate script entrypoint (e.g., `app.py`) to encapsulate the Gradio app and environment bootstrapping.

---

## License

This project is provided under the MIT License (see LICENSE file).

---

