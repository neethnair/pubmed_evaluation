# PubMedQA classification evaluation
This project was to evaluate LLM accuracy using abstracts from Pubmed.


The data used was from https://pubmedqa.github.io/

The LLMs for evaluations used were
1. "anthropic:claude-haiku-4-5-20251001"
2. "ollama:gemma4:e2b"
3. "anthropic:claude-sonnet-5"

Gemma4:e2b was hosted locally and used Ollama to call.

Main evaluation was performed over 'Label accuracy' and 'JSON validation'.
