✈️ TravelGenie AI — Intelligent Multi-Agent Travel Planning System

TravelGenie AI is an end-to-end AI travel planning application that converts a user's natural-language travel requirements into a personalized travel plan. It uses multiple specialized AI agents to research flights, find suitable hotels, create day-by-day itineraries, and generate a final travel response.

The system is built using LangGraph, LangChain, FastAPI, Groq LLMs, PostgreSQL, Tavily, and AviationStack.

🎯 Project Overview

Planning a trip often requires searching across multiple platforms for flights, hotels, destinations, and activities.

TravelGenie AI brings these tasks together into a single AI-powered workflow.

The user simply provides a request such as:

"Plan a 5-day trip to Dubai for two people with a budget of $1,500."

The system automatically processes the request through multiple specialized agents and generates a structured travel plan.

🤖 Multi-Agent Architecture

The system consists of four specialized agents:

✈️ Flight Agent — searches and analyzes flight information.
🏨 Hotel Agent — researches accommodation options.
🗺️ Itinerary Agent — creates a practical day-by-day travel itinerary.
🧠 Response Agent — combines the information and generates the final response.

These agents are coordinated through a LangGraph workflow, allowing information to move between different stages of the planning process.

🚀 Key Features
✈️ Real-time flight information using AviationStack
🏨 Hotel and destination research using Tavily
🤖 Multi-agent orchestration using LangGraph
🧠 LLM-powered reasoning using Groq
📝 Personalized day-by-day itinerary generation
🌐 FastAPI backend
💻 Web-based user interface
💾 PostgreSQL-based conversation state persistence
🔄 Structured workflow for travel planning
🛠️ Technology Stack

Programming & Backend

Python
FastAPI
Jinja2
HTML/CSS/JavaScript

AI & LLM

LangGraph
LangChain
Groq LLMs

Database

PostgreSQL

External APIs

AviationStack
Tavily
🔄 How the System Works

User Request

↓

Travel Request Analysis

↓

Flight Agent → Flight information

↓

Hotel Agent → Accommodation research

↓

Itinerary Agent → Day-by-day plan

↓

Response Agent

↓

Final Personalized Travel Plan

📌 Example

A user can enter:

"Plan a 3-day trip to Tokyo with a budget of $1,200."

TravelGenie AI processes the request and provides:

✈️ Flight suggestions
🏨 Hotel recommendations
📅 3-day itinerary
💰 Budget-conscious suggestions
📍 Recommended activities and places
📂 Project Structure
TravelGenie-AI/
│
├── app.py                 # FastAPI application
├── backend.py             # Multi-agent LangGraph workflow
├── requirements.txt       # Project dependencies
│
├── static/                # Frontend assets
├── templates/             # HTML templates
│
└── tools/
    ├── flight_search.py   # Flight search integration
    └── web_search.py      # Web research integration
⚙️ Environment Configuration

Create a .env file containing the required API credentials:

DATABASE_URL=postgresql://user:password@localhost:5432/travel_db
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DEFAULT_ORIGIN_IATA=DAC
▶️ Running the Project

Create a virtual environment:

python -m venv .venv

Activate it:

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Start the application:

python app.py

The application can then be accessed through the local web interface.

🔌 API
Health Check
GET /health
Generate Travel Plan
POST /api/travel

Example:

{
  "message": "Plan a 3-day trip to Tokyo with a budget of $1200"
}
💡 What I Built

The main focus of this project was to build a real-world multi-agent AI application rather than a simple chatbot.

It demonstrates how multiple specialized AI agents can collaborate, use external tools and APIs, maintain conversation state, and combine their outputs into a useful end-to-end application.

This project also gave me hands-on experience with LangGraph agent orchestration, LLM integration, API/tool calling, FastAPI backend development, and persistent state management.