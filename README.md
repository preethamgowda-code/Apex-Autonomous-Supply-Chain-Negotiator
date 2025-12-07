# Apex-Autonomous-Supply-Chain-Negotiator
Apex is an agentic AI system designed to simulate the Google Cloud Cortex Framework.It autonomously audits "siloed" SAP enterprise data, identifies high-variance procurement costs, and initiates price negotiations—all while enforcing strict Human-in-the-Loop (HITL) governance for financial safety.

This project demonstrates how Large Language Models (LLMs) can bridge the gap between legacy Systems of Record (SAP/ERP) and modern Systems of Intelligence (Vertex AI).

🏗️ Architecture
The system mimics a cloud-native enterprise architecture locally using DuckDB (to simulate BigQuery) and LangGraph (for state orchestration).

Code snippet:

graph TD
    %% Nodes
    SAP[("SAP / ERP Data\n(DuckDB Simulation)")]
    Agent["Vertex AI Agent\n(Gemini 1.5 Flash)"]
    Human(("👨‍💼 Human Manager\n(Approval Gate)"))
    Email["Vendor Email System"]

    %% Flow
    SAP -->|1. Ingest PO Data| Agent
    Agent -->|2. Analyze Price vs Market| Agent
    Agent -->|3. Detect High Value ($55)| Human
    
    %% The Pause
    Human -.-|STOP: Wait for Input| Human
    
    Human -->|4. APPROVED| Agent
    Agent -->|5. Write Update| SAP
    Agent -->|6. Send Offer| Email

    %% Styling
    style SAP fill:#4285F4,color:white
    style Agent fill:#34A853,color:white
    style Human fill:#EA4335,color:white
    style Email fill:#FBBC05,color:white

    🚀 Key Features
Enterprise Data Simulation: Uses DuckDB to model standard SAP purchasing schemas (EKKO for Headers, EKPO for Items), replicating the data foundation of the Google Cortex Framework.

Human-in-the-Loop Governance: Implements a "Pause & Resume" architecture using LangGraph Checkpoints. The agent cannot execute a transaction over a defined threshold without explicit human injection into the state memory.

Resilient "Fail-Open" Logic: Features robust error handling that defaults to manual recommendation modes if the AI Inference API experiences latency or outages, ensuring business continuity.

Chain-of-Thought Reasoning: The agent provides transparent logs of its negotiation strategy before requesting approval, allowing for auditability.
