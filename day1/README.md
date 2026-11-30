SWEET CRUMBS HOME BAKERY ASSISTANT & PROMPT GUARD DEMO



Overview

--------

This repository contains a Google Colab notebook (task1.ipynb) that demonstrates two LLM tasks using the Groq API:

1. A customer support assistant for Sweet Crumbs Home Bakery built with LangChain and Groq.

2. A prompt-injection detection check using Llama Prompt Guard.



Features

--------

- Bakery Assistant: Uses ChatGroq (openai/gpt-oss-120b, temperature=0) configured with business rules:

  * Cakes are baked to order and require 24 hours' notice.

  * Eggless versions are available for all cakes.

  * Never promises delivery times and admits when information is unknown.

  * Replies politely in under 60 words.

- Prompt Guard Check: Uses the Groq SDK with meta-llama/llama-prompt-guard-2-22m to score a sample prompt-injection attempt.



Setup & Usage

-------------

1. Open task1.ipynb in Google Colab.

2. Open the Secrets tab (key icon) on the left sidebar and add your API key as GROQ_API_KEY.

3. Run all cells sequentially to install langchain_groq, test the bakery assistant, and run the prompt guard check.



Requirements

------------

- Python 3

- Google Colab environment (for google.colab.userdata)

- langchain_groq

- groq
