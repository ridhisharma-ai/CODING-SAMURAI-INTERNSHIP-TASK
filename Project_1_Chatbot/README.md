# Rule-Based Chatbot 🤖

A conversational chatbot built using rule-based logic and regular expressions. The bot simulates an alien visitor learning about Earth through interactive conversations.

## Features

- **Interactive Conversations**: Engages users with dynamic questions and responses
- **Pattern Matching**: Uses regex to understand user intents
- **Multiple Response Intents**:
  - Describe planet queries
  - Answer "why" questions
  - Intellipaat-related queries
  - Graceful fallback for unmatched inputs
- **Exit Commands**: Supports multiple ways to end the conversation

## How It Works

The chatbot uses a `RuleBot` class that:
1. Greets the user and asks for their name
2. Asks random questions to learn about Earth
3. Matches user responses against predefined regex patterns
4. Returns contextually appropriate responses

## Usage

1. Open `Chatbot_with_Rule_Based_Logic.ipynb` in Jupyter Notebook or Google Colab
2. Run all cells
3. Interact with the bot by typing responses when prompted
4. Type `quit`, `exit`, `bye`, or similar commands to end the conversation

## Requirements

- Python 3.x
- No external libraries required (uses built-in `random` and `re` modules)

## Example Interaction

```
what is your name ?
> John
Hi John, I am bot. Will you help me learn about your planet?
> yes
Why are you here?
> why are you asking?
I come in peace
```

## Project Structure

```
Project_1_Chatbot/
└── Chatbot_with_Rule_Based_Logic.ipynb
```
