# SchemeSathi AI — Government Scheme Eligibility Copilot

SchemeSathi helps citizens quickly discover which government schemes they qualify for using a guided questionnaire and source-backed AI reasoning (RAG).

## What it does
- Collects basic profile info (state, age, income, etc.)
- Retrieves relevant schemes from verified sources
- Shows eligibility status with reasons
- Provides document checklist + apply steps
- Supports Hindi + English
- Includes official citations for trust

## Tech Stack
- Amazon Bedrock (LLM reasoning)
- Amazon Titan Embeddings (vector embeddings)
- Amazon S3 (scheme corpus)
- Vector Search (OpenSearch k-NN)
- AWS Lambda + API Gateway
- DynamoDB TTL (session state)
- AWS Translate (Hindi/English)

## Hackathon Artefacts (Kiro Export)
- requirements.md
- design.md
