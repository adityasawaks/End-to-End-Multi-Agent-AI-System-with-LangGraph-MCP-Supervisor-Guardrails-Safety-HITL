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

