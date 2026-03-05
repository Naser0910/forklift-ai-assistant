# forklift-ai-assistant
# AI Service Platform for Forklift Sales & Maintenance

## Overview
This project implements a role-aware AI assistant designed to support sales and service workflows for forklift businesses.  
The system integrates a FastAPI backend with an LLM (Gemini API) and a retrieval system to provide operational assistance.

## Key Features
- LLM-based assistant with tool/function calling
- RAG retrieval from company troubleshooting knowledge base
- Role-based authorization enforcement
- Database-backed service and inventory queries
- Secure PHP ↔ AI server communication via HMAC verification

## Architecture
User → Web Platform (PHP) → FastAPI AI Server → LLM + Tools → Database

## Technologies
- Python
- FastAPI
- Gemini API
- MySQL
- RAG Retrieval
- HMAC Authentication

## Example Use Cases
- Checking forklift inventory availability
- Creating service requests
- Troubleshooting technical issues
- Accessing company policy information

## Security Considerations
- All operational data is retrieved through controlled tools
- Role-based authorization enforced at server level
- Sensitive configuration handled via environment variables

## How to Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload
