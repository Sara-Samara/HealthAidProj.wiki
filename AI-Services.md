# 🤖 AI Services & Symptom Checker

![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![Auth](https://img.shields.io/badge/Auth-Bearer%20Token-blue?style=for-the-badge)
![Logic](https://img.shields.io/badge/Logic-Rule--Based%20Inference-orange?style=for-the-badge)

---

## 🌟 Overview
The **AI Services Module** acts as the first line of defense in the HealthAid ecosystem. It provides an intelligent **Symptom Checker** designed to triage patients before they book a consultation.

In a crisis context (like Gaza), medical resources are scarce. This service helps reduce the load on doctors by:
1.  **Identifying Critical Emergencies:** Immediately directing patients with severe symptoms (e.g., chest pain) to the Emergency API.
2.  **Providing Self-Care Advice:** Offering preliminary guidance for common ailments (flu, headaches).
3.  **Routing:** Suggesting the appropriate specialist for ambiguous symptoms.

---

## 🏗️ Architectural Design

The AI module is built using the **Strategy Pattern** via Dependency Injection.

*   **Interface (`IAiService`):** Defines the contract for symptom analysis.
*   **Implementation (`AiService`):** Currently implements a **Rule-Based Inference Engine** (Keyword Analysis) to simulate AI responses with low latency and zero cost.
*   **Scalability:** Thanks to this architecture, the current logic can be swapped for a Live LLM (e.g., OpenAI/ChatGPT) implementation in the future by simply creating a new class `OpenAiService` that implements `IAiService`, without changing a single line in the Controller.

### 🧠 Logic Flowchart
The following diagram illustrates how the current engine processes patient inputs:

```mermaid
graph TD
    Start([User Input: Symptoms]) --> Process[Normalize & Tokenize String]
    Process --> CheckCritical{Contains 'Chest Pain' or 'Heart'?}
    
    CheckCritical -- Yes --> CriticalAlert[🔴 Return CRITICAL ALERT: Trigger SOS]
    CheckCritical -- No --> CheckViral{Contains 'Fever' or 'Headache'?}
    
    CheckViral -- Yes --> ViralAdvice[🟠 Return Viral/Flu Advice]
    CheckViral -- No --> CheckStomach{Contains 'Stomach' or 'Pain'?}
    
    CheckStomach -- Yes --> StomachAdvice[🟡 Return Gastro Advice]
    CheckStomach -- No --> GeneralAdvice[🔵 Return General Consultation Recommendation]

---

##🔌 Endpoint Reference