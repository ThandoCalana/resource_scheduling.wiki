This section describes how database results become readable for the LLM, how the assistant maintains conversational context, and how the Llama model generates natural answers.

1. Context Formatting for LLM

LLMs cannot read DataFrames directly.
So the system converts SQL results into bullet point summaries.

Example:

• Andrew | 2023-10-13 09:00 to 10:00 | Daily Stand-Up | Load 60 percent

This gives the LLM enough structured context to produce accurate text.

2. Conversation Memory

The assistant stores short-term memory, including:

User messages

Detected intents

Previously mentioned names

Prior filters

Memory is capped so it remains lightweight.

This enables:

Follow-up questions

Multi turn queries

Applying previous context

3. LLM Integration with Ollama and Llama
ask_llama()

This function sends the following to the Llama model:

System prompt that defines behaviour

Meeting summaries from SQL

Conversation history

User’s current message

The model returns a natural-sounding message based on the provided data.

It never returns raw SQL or database structures.
It always speaks as a helpful colleague.