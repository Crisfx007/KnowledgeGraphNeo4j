# 📊 Industry Knowledge Graph & Streamlit Interface

## 📌 Overview
This repository contains two Jupyter notebooks that work together to build and interact with an **industry-level knowledge graph** stored in Neo4j.

- **`IndustryLevelKG.ipynb`** → Backend pipeline for constructing and populating the graph using Groq API classification.  
- **`Streamlit.ipynb`** → Environment setup for a Streamlit-based frontend to explore the graph via a public URL.

---

## 🧠 IndustryLevelKG.ipynb – Knowledge Graph Builder

**Purpose**  
Creates a structured knowledge graph in Neo4j by classifying industry-related data into a hierarchical structure.

**Workflow**
1. **Setup**
   - Installs required packages (`neo4j`, `groq`, etc.).
   - Connects to Neo4j AuraDB using provided credentials.

2. **Load Data**
   - Reads JSON files containing industries, categories, subcategories, and companies.

3. **Classification**
   - Uses Groq API to classify data:
     ```
     Industry → Category → Subcategory
     ```

4. **Graph Construction**
   - Creates **nodes** (Industry, Category, Subcategory, Company).
   - Creates **relationships** between these nodes to represent real-world links.

5. **Data Layer**
   - Uses `Neo4jDataLayer` class for database operations and session handling.

---

## 🌐 Streamlit.ipynb – Web Interface Setup

**Purpose**  
Sets up a Streamlit environment and exposes it online using Ngrok for public access.

**Workflow**
1. **Setup**
   - Installs `streamlit`, `neo4j`, `pyngrok`, `groq`, and other dependencies.

2. **Ngrok Integration**
   - Authenticates Ngrok to create a public tunnel to the local app.

3. **App Bootstrap**
   - Generates a placeholder `app.py` file (UI logic to be implemented).

4. **Run App**
   - Starts the Streamlit server.
   - Provides a public Ngrok URL to access the app.

---

## 🔄 System Flow

```mermaid
flowchart LR
    A[JSON Data] --> B[Groq API Classification]
    B --> C[Structured JSON]
    C --> D[Neo4j Knowledge Graph]
    D --> E[Streamlit App UI]

🚀 **How to use**
1. Build the Knowledge Graph
Open and run IndustryLevelKG.ipynb.

Make sure you have:

Neo4j AuraDB credentials.

Groq API key.

Properly formatted JSON data.

2. Launch the Streamlit App
Open and run Streamlit.ipynb.

Ngrok will generate a public URL for the app.
