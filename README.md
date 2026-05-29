

```markdown
# 🍽️ NextBite — AI-Powered Calorie Tracker with Claude + Notion

An automated daily calorie tracking assistant that seamlessly bridges
**Claude.ai** to a **Notion Database** using the native Notion Connector.
Instead of manually logging meals into spreadsheets, users can simply describe their food in natural language — and Claude estimates, structures, and logs the data automatically.


---

## 📌 Project Overview

Manually tracking calories and macro-nutrients is slow, tedious, and prone to entry friction. **NextBite** turns data entry into a simple conversation by using LLM-powered parsing to manage physical health logs.

### 🚀 Core Features
* **Conversational Meal Logging:** Dictate or type regular sentences like *"I just had a chicken salad with rice for lunch"*. Claude estimates calories, breaks down macros, identifies the meal type, and timestamps it.

* **Real-Time Progress Tracking:** Query Claude instantly with queries like *"How many calories have I consumed today?"* to get a read-write aggregated status directly from your database.

* **On-Demand Goal Auditing:** A custom configured Claude Skill dynamically analyzes multi-day calorie trends against target benchmarks.

---

## 🧠 Key Concepts & Tool Stack

| Tool / Concept | Core Functional Purpose |
| :--- | :--- |
| **Claude.ai** | Primary AI engine executing natural language processing (NLP) and contextual data synthesis. |
| **Notion** | Relational database backend hosting structured `Calorie Logs` and `Macro Targets`. |
| **Notion Connector** | Safe secure API gateway enabling Claude to read and write records directly. |
| **Claude.ai Projects** | Container for keeping persistent project context, target goals, and layout schemas active. |
| **Claude Skills** | Custom on-demand analytical tools designed to calculate goal progress metrics. |
| **Iterative Prompting** | Tailoring system behavior and data structure through natural, back-and-forth conversational refinement. |

---

## 🏗️ Architecture Design

```text
┌─────────────────────────────────────────────────────────┐
│                      Claude.ai                          │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │           Project: "NextBite"                     │  │
│  │                                                   │  │
│  │  ┌─────────────────────┐  ┌────────────────────┐  │  │
│  │  │ Project Instructions│  │   Skills           │  │  │
│  │  │ (Persistent Context)│  │   - Goal Progress  │  │  │
│  │  │ - Tracker layout    │  │     Checker        │  │  │
│  │  │ - Calorie target    │  │                    │  │  │
│  │  │ - Macro goals       │  │                    │  │  │
│  │  │ - Logging format    │  │                    │  │  │
│  │  └─────────────────────┘  └────────────────────┘  │  │
│  └───────────────────────────────────────────────────┘  │
│                         │                               │
│                   Notion Connector                      │
│                    (Read / Write)                       │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    Notion Workspace                     │
│                                                         │
│  ┌──────────────────────┐  ┌─────────────────────────┐  │
│  │   Calorie Logs DB    │  │   Macro Targets DB      │  │
│  │                      │  │                         │  │
│  │  - Item Name         │  │  - Nutrient             │  │
│  │  - Calories          │  │  - Daily Target (g)     │  │
│  │  - Protein (g)       │  │  - Current Intake       │  │
│  │  - Carbs (g)         │  │                         │  │
│  │  - Fats (g)          │  │                         │  │
│  │  - Meal Type         │  │                         │  │
│  │  - Date              │  │                         │  │
│  └──────────────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────┘

```

    
### 🔄 End-to-End Data Flow

1. **User Input:** The user describes a meal context inside Claude's chat interface.
2. **AI Processing:** Claude references the system's *Project Instructions*, parses the items, estimates nutritional stats, and calls the *Notion Connector*.
3. **Database Write:** A raw record row is cleanly appended into the Notion Workspace database.
4. **Insight Querying:** When requested, Claude reads the daily entries, runs calculations, and surfaces an executive status summary inside the chat.

---

## 📝 What I Learned

* 🔗 **Application Integration:** Mastered linking cloud application ecosystems using managed platform connectors.
* 🔍 **Database Exploration:** Utilized LLMs to map, analyze, and map custom structural relational tables.
* 📋 **Context Engineering:** Structured rigid *Project Instructions* to lock in baseline functional personas across continuous user sessions.
* 💎 **Skill Development:** Created specific specialized tool runtimes (*Goal Progress Checker*) for dedicated numerical auditing.

---

## 🔗 Live Implementation References

| Workspace Resource Asset | Secure Shared Resource Destination Link |
| --- | --- |
| 📝 **Calorie Tracker Setup Session** | [Claude Workspace Blueprint Conversation](https://claude.ai/share/e0ee9c2c-cb71-4bb9-bcd4-c3f05ed3913e)) |
| 🍗 **Meal Logging Execution Trace** | [Claude Active Logging Context Trace](https://claude.ai/share/e0002f61-c65b-4fca-8118-f27ddd7af06c)) |
| 📊 **Production Production View** | [Live Notion Calorie Tracker Template Link]((https://www.notion.so/NextWork-Calorie-Tracker-1e78397da7f883e89b30810effb5d49a#4ab8397da7f8833992e501c92c254009)) |

---

## 📸 Project Screenshots

| System Workflow Area | Live Visual Preview |
**Notion Production Tracker Dashboard** 
(<img width="1176" height="369" alt="view png" src="https://github.com/user-attachments/assets/a07e999e-1f8a-41ab-9b47-8270667b7498" />)
**Claude.ai Centralized Project Portal** 
(<img width="1528" height="751" alt="dashboard png" src="https://github.com/user-attachments/assets/ce4000fd-a0cf-4f64-8d4e-7826ad4676e8" />) 
**Conversational Meal Parsing Interaction** 
(<img width="937" height="696" alt="chat png" src="https://github.com/user-attachments/assets/c2011c84-4cd3-4bfc-8912-dcdf6e70245a" />) 
**Formatted Daily Aggregation Summary** 
(<img width="940" height="631" alt="response png" src="https://github.com/user-attachments/assets/27d71178-6e12-4813-9431-bad8a8037af4" />) 
**Goal Checker Skill Execution** *(Secret Mission)* |
(<img width="1441" height="232" alt="output png" src="https://github.com/user-attachments/assets/c950dddf-7914-41e6-b4ad-97bacc694952" />
) 

---

## 💡 Recommended Repository Additions

To optimize this portfolio asset for prospective tech recruiters, consider enriching your file base with the following structure:

* **`/prompts` Folder:** Store your static markdown files for `project-instructions.md` and `goal-checker-skill.md` to highlight your technical prompt engineering skills.
* **`/data` Folder:** Export your real calorie tracking history as a `sample-logs.csv` directly from Notion (`... -> Export -> CSV`) to demonstrate data handling.

---



## 👤 Author

**Fardin**

* Project: AI-Powered Calorie Tracker with Claude + Notion (Generative AI Developer Series)

```

```
