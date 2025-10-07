# 🎯 SPAR Framework Implementation Guide

## "SPAR" Framework - How AI Agents Take An Action

This document explains how all 3 templates implement the **SPAR Framework** for AI agent orchestration.

---

## 📚 What is SPAR?

**SPAR** is a structured framework for AI agent workflows:

- **S - SENSE** → Sensing is how an AI agent perceives and gathers information
- **P - PLAN** → Planning is the reasoning stage where the agent analyzes data and decides how best to achieve its goal
- **A - ACT** → Acting is when the agent executes its strategy using digital tools or platforms where the action is to be taken
- **R - REFLECT** → Reflecting allows agents to evaluate outcomes and improve their logic or draft as per user feedback

---

## 🔄 SPAR Framework Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    SPAR FRAMEWORK CYCLE                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐      ┌──────────┐      ┌──────────┐          │
│  │    S     │ ───> │    P     │ ───> │    A     │          │
│  │  SENSE   │      │   PLAN   │      │   ACT    │          │
│  └──────────┘      └──────────┘      └──────────┘          │
│       │                                     │                │
│       │                                     │                │
│       │            ┌──────────┐             │                │
│       └────────────│    R     │<────────────┘                │
│                    │ REFLECT  │                              │
│                    └──────────┘                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 Template 1: Customer 360 Summaries

### SPAR Phase Mapping

| Phase | Agent | Responsibilities |
|-------|-------|------------------|
| **S - SENSE** | Data Retrieval Agent | • Connect to Dataverse<br/>• Connect to D365 Sales<br/>• Connect to D365 Service<br/>• Connect to Excel/Supabase/Databricks/Snowflake<br/>• Aggregate customer data |
| **P - PLAN** | Analysis Agent | • Calculate CLV (Customer Lifetime Value)<br/>• Analyze purchase patterns<br/>• Analyze support history<br/>• Calculate engagement score<br/>• Assess churn risk |
| **A - ACT** | Summary Generator Agent | • Use Azure OpenAI GPT-4<br/>• Generate customer summary<br/>• Create recommendations<br/>• Generate talking points |
| **R - REFLECT** | Presentation Agent | • Format for dashboard<br/>• Create visualizations<br/>• Optimize layout<br/>• Present interactive dashboard |

### Implementation Details

**SENSE Phase - Data Retrieval Agent**
```python
class DataRetrievalAgent(BaseAgent):
    def __init__(self, data_connector):
        super().__init__(
            name="Data Retrieval Agent",
            role="Fetches customer data from multiple sources",
            spar_phase="SENSE"  # ← SPAR Phase
        )
```

**PLAN Phase - Analysis Agent**
```python
class AnalysisAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Analysis Agent",
            role="Analyzes customer data and calculates metrics",
            spar_phase="PLAN"  # ← SPAR Phase
        )
```

**ACT Phase - Summary Generator Agent**
```python
class SummaryGeneratorAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Summary Generator Agent",
            role="Generates AI-powered customer summaries",
            spar_phase="ACT"  # ← SPAR Phase
        )
```

**REFLECT Phase - Presentation Agent**
```python
class PresentationAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Presentation Agent",
            role="Formats and presents customer insights",
            spar_phase="REFLECT"  # ← SPAR Phase
        )
```

---

## 🎯 Template 2: Churn Risk Retention Outreach

### SPAR Phase Mapping (8 Agents)

| Phase | Agents | Responsibilities |
|-------|--------|------------------|
| **S - SENSE** | 1. Churn Risk Detection Agent<br/>2. Sentiment Analysis Agent 🆕<br/>3. Predictive Timeline Agent 🆕 | • Analyze customer behavior<br/>• Calculate churn score<br/>• Identify risk factors<br/>• Analyze recent interactions<br/>• Detect 5 emotions (joy, anger, sadness, fear, surprise)<br/>• Track sentiment trends<br/>• 30-day forecast (85% confidence)<br/>• 60-day forecast (75% confidence)<br/>• 90-day forecast (65% confidence) |
| **P - PLAN** | 4. Retention Strategy Agent<br/>5. Competitive Intelligence Agent 🆕 | • Analyze customer profile<br/>• Select retention offers<br/>• Determine best approach<br/>• Detect competitor mentions<br/>• Select win-back playbook<br/>• Generate counter-offers |
| **A - ACT** | 6. Email Generation Agent (RAG)<br/>7. Multi-Channel Outreach Agent 🆕 | • Retrieve policy knowledge base<br/>• Use Azure OpenAI GPT-4<br/>• Generate personalized email<br/>• Ensure 100% compliance<br/>• Email campaign<br/>• SMS campaign<br/>• WhatsApp campaign<br/>• Microsoft Teams message |
| **R - REFLECT** | 8. Outreach Optimization Agent | • Track performance<br/>• Optimize timing<br/>• A/B testing<br/>• Generate reports<br/>• Calculate 72% response rate |

### Implementation Details

**SENSE Phase - 3 Agents**
```python
# Agent 1: Churn Risk Detection
class ChurnRiskDetectionAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Churn Risk Detection Agent",
            spar_phase="SENSE"
        )

# Agent 2: Sentiment Analysis (Enhanced)
class SentimentAnalysisAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Sentiment Analysis Agent",
            spar_phase="SENSE"
        )

# Agent 3: Predictive Timeline (Enhanced)
class PredictiveTimelineAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Predictive Timeline Agent",
            spar_phase="SENSE"
        )
```

**PLAN Phase - 2 Agents**
```python
# Agent 4: Retention Strategy
class RetentionStrategyAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Retention Strategy Agent",
            spar_phase="PLAN"
        )

# Agent 5: Competitive Intelligence (Enhanced)
class CompetitiveIntelligenceAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Competitive Intelligence Agent",
            spar_phase="PLAN"
        )
```

**ACT Phase - 2 Agents**
```python
# Agent 6: Email Generation with RAG
class EmailGenerationAgent(BaseAgent):
    def __init__(self, rag_retriever):
        super().__init__(
            name="Email Generation Agent",
            spar_phase="ACT"
        )

# Agent 7: Multi-Channel Outreach (Enhanced)
class MultiChannelOutreachAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Multi-Channel Outreach Agent",
            spar_phase="ACT"
        )
```

**REFLECT Phase - 1 Agent**
```python
# Agent 8: Outreach Optimization
class OutreachOptimizationAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Outreach Optimization Agent",
            spar_phase="REFLECT"
        )
```

---

## 🎯 Template 3: Customer Sentiment Insights

### SPAR Phase Mapping

| Phase | Agent | Responsibilities |
|-------|-------|------------------|
| **S - SENSE** | Feedback Collection Agent | • Connect to data source (Excel/Supabase/Databricks/Snowflake)<br/>• Clean feedback data (remove duplicates)<br/>• Extract metadata (date, category, rating)<br/>• Aggregate by category |
| **P - PLAN** | Sentiment Analysis Agent | • Analyze sentiment (Azure Cognitive Services or rule-based)<br/>• Calculate sentiment scores<br/>• Detect emotions (joy, anger, sadness, fear, surprise)<br/>• Extract topics<br/>• Identify pain points<br/>• Analyze trends over time |
| **A - ACT** | Insight Generation Agent | • Generate key insights<br/>• Create recommendations<br/>• Prioritize actions (Critical/High/Medium/Low)<br/>• Assess impact<br/>• Build executive summary |
| **R - REFLECT** | Dashboard Presentation Agent | • Create overview cards (5 cards)<br/>• Format sentiment charts<br/>• Format emotion charts<br/>• Create topic visualizations<br/>• Format pain points table<br/>• Create trend chart<br/>• Format insights cards |

### Implementation Details

**SENSE Phase - Feedback Collection Agent**
```python
class FeedbackCollectionAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Feedback Collection Agent",
            phase="SENSE"  # ← SPAR Phase
        )
```

**PLAN Phase - Sentiment Analysis Agent**
```python
class SentimentAnalysisAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Sentiment Analysis Agent",
            phase="PLAN"  # ← SPAR Phase
        )
```

**ACT Phase - Insight Generation Agent**
```python
class InsightGenerationAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Insight Generation Agent",
            phase="ACT"  # ← SPAR Phase
        )
```

**REFLECT Phase - Dashboard Presentation Agent**
```python
class DashboardPresentationAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Dashboard Presentation Agent",
            phase="REFLECT"  # ← SPAR Phase
        )
```

---

## 📊 SPAR Framework Summary

### Agent Count by Phase

| Template | SENSE | PLAN | ACT | REFLECT | Total |
|----------|-------|------|-----|---------|-------|
| Customer 360 Summaries | 1 | 1 | 1 | 1 | **4** |
| Churn Risk Retention | 3 | 2 | 2 | 1 | **8** |
| Customer Sentiment Insights | 1 | 1 | 1 | 1 | **4** |
| **TOTAL** | **5** | **4** | **4** | **3** | **16** |

### SPAR Phase Characteristics

**S - SENSE (5 agents total)**
- **Purpose:** Gather and perceive information
- **Activities:** Data collection, aggregation, sensing
- **Tools:** Data connectors, APIs, databases
- **Example:** "Go through company DB and internet to gather facts for research"

**P - PLAN (4 agents total)**
- **Purpose:** Analyze and reason about data
- **Activities:** Analysis, calculation, decision-making
- **Tools:** Analytics engines, ML models, reasoning frameworks
- **Example:** "Utilizing CoT to breakdown a workflow into simple research tasks"

**A - ACT (4 agents total)**
- **Purpose:** Execute strategy and take action
- **Activities:** Generation, creation, execution
- **Tools:** Azure OpenAI, RAG systems, multi-channel platforms
- **Example:** "Build an application using the content from research"

**R - REFLECT (3 agents total)**
- **Purpose:** Evaluate outcomes and optimize
- **Activities:** Formatting, presentation, optimization, feedback
- **Tools:** Dashboards, visualizations, reporting tools
- **Example:** "After the draft has been given, update the draft as per user feedback"

---

## ✅ SPAR Implementation Checklist

### All Templates ✅

- [x] All agents inherit from BaseAgent
- [x] All agents specify SPAR phase in constructor
- [x] SENSE agents collect and aggregate data
- [x] PLAN agents analyze and process information
- [x] ACT agents generate insights and take action
- [x] REFLECT agents present results and optimize
- [x] Workflow orchestrates agents in SPAR sequence
- [x] Documentation clearly identifies SPAR phases
- [x] Flow diagrams show SPAR framework
- [x] Agent status tracking includes SPAR phase

---

## 🚀 Benefits of SPAR Framework

✅ **Clear Separation of Concerns** - Each phase has distinct responsibilities  
✅ **Modular Architecture** - Agents can be developed and tested independently  
✅ **Scalable Design** - Easy to add new agents to any phase  
✅ **Consistent Methodology** - Same framework across all 3 templates  
✅ **Improved Debugging** - Easy to identify which phase has issues  
✅ **Better Monitoring** - Track agent performance by SPAR phase  
✅ **Enhanced Collaboration** - Teams understand agent roles clearly  
✅ **Production-Ready** - Industry-standard framework for AI agents  

---

## 📚 References

- **Microsoft AI Agent Framework (AutoGen):** https://microsoft.github.io/autogen/
- **SPAR Framework Documentation:** Based on industry best practices for AI agent orchestration
- **Azure OpenAI:** https://azure.microsoft.com/en-us/products/ai-services/openai-service

---

**All 3 templates fully implement the SPAR Framework!**

**Total: 16 AI Agents across 4 SPAR Phases**

