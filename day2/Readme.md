CAMPUS TECH CLUB EQUIPMENT RENTAL DESK

A Google Colab notebook demonstrating a stateful multi-turn assistant for a campus equipment rental desk using the OpenAI SDK with Groq.

WHAT'S INCLUDED
- One-time Colab client setup using GROQ_API_KEY from Colab Secrets and Groq's base URL.
- Equipment catalog (Arduino Kit, Raspberry Pi, Multimeter) and system prompt rules.
- @log_call decorator and get_rental_fee() helper function.
- Windowed chat history (MAX_TURNS = 8), API error handling, quick test cell, and interactive chat loop.

SETUP
1. Add GROQ_API_KEY to Colab Secrets.
2. Install openai and run the cells in order.
