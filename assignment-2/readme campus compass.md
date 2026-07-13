# Compus Compass: An acadmeic policy chatbot
Campus compass answers question from student based on the academic handbook 
**Faculty of Arts & Science Academic Handbook**. 

The chatbot has a distinct personality (academic humour, warm and encouraging) and maintains conversation memory throughout a session.

## Interface
Implemented with **Gradio** (`gr.ChatInterface`). 
Running the final notebook cell launches a local web app and provide a public URL.

## Services

### Service 1 — API back end (`check_deadline`)
Uses the free [date.nager.at](https://date.nager.at) public-holidays API to tell the user whether a date is a Canadian public holiday and to compute the next business day.

### Service 2 — Semantic query (`answer_policy_question`, `summarize_policy`, `draft_email`)
Semantic search over the Academic Handbook and retrieves relevent texts, which are used to ground the LLM's answers, summaries, and email drafts.

### Service 3 — Function calling (`chat`)
The chat agent uses OpenAI function calling. It selects the appropriate tools based on the user's input, execute them as needed and generate a final reply.

## Guardrails
The agent refuses to reveal or modify its instructions. This is enforced both by a regex pre-filter and system prompt rules.

Restricted topics: the assistant refuses to discuss cats/dogs, horoscopes/zodiac signs, or Taylor Swift.

## Embedding process
The handbook PDF is loaded with `PyPDFLoader`, split in to text chuncks. Each chunk is then converted into semantic vector using openAI's embeddings meodel. Those vectors are stored in a FAISS vector database, which allows the chatbot to efficiently retrieve the handbook passage that are most semantically similar to the user's question. 

## Libraries
Uses only the course's standard setup: `openai`, `gradio`, `langchain-community`, `langchain-text-splitters` (PDF loading + chunking),`python-dotenv`, `requests` etc...

## Configuration
Before running the application, rename .secrets(2).template to .secrets and add your own OpenAI API key as the OPENAI_API_KEY environment variable.