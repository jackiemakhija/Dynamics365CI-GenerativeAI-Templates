# 📁 Repository Folder Structure

## Complete Directory Layout

```
Dynamics365CI-GenerativeAI-Templates/
│
├── 📄 README.md                                    # Main repository documentation
├── 📄 FOLDER_STRUCTURE.md                          # This file
│
├── 📁 Customer-360-Summaries/                      # ✅ Template 1: Customer Intelligence
│   ├── 📄 README.md                                # Complete documentation
│   ├── 📄 QUICKSTART.md                            # 5-minute setup guide
│   ├── 📄 INSTALLATION_GUIDE.md                    # Detailed setup instructions
│   ├── 📄 DEMO_GUIDE.md                            # Presentation script
│   ├── 📄 PROJECT_SUMMARY.md                       # Project overview
│   ├── 📄 AGENT_INFO.md                            # Agent specifications
│   ├── 📄 DELIVERY_SUMMARY.md                      # Delivery checklist
│   ├── 📄 .env.example                             # Environment variables template
│   ├── 📄 requirements.txt                         # Python dependencies
│   ├── 📄 app.py                                   # Main Flask application
│   ├── 📄 test_workflow.py                         # Workflow testing script
│   ├── 📄 start_demo.bat                           # Windows startup script
│   ├── 📄 start_demo.sh                            # Mac/Linux startup script
│   │
│   ├── 📁 agents/                                  # AI Agent implementations
│   │   ├── 📄 base_agent.py                        # Base agent class
│   │   ├── 📄 data_retrieval_agent.py              # SENSE phase
│   │   ├── 📄 analysis_agent.py                    # PLAN phase
│   │   ├── 📄 summary_generator_agent.py           # ACT phase
│   │   └── 📄 presentation_agent.py                # REFLECT phase
│   │
│   ├── 📁 connectors/                              # Data source connectors
│   │   ├── 📄 base_connector.py                    # Base connector class
│   │   ├── 📄 connector_factory.py                 # Factory pattern
│   │   ├── 📄 excel_connector.py                   # Excel data source
│   │   ├── 📄 supabase_connector.py                # Supabase PostgreSQL
│   │   ├── 📄 databricks_connector.py              # Databricks Delta Lake
│   │   └── 📄 snowflake_connector.py               # Snowflake warehouse
│   │
│   ├── 📁 workflows/                               # Agent orchestration
│   │   └── 📄 customer360_workflow.py              # Main workflow
│   │
│   ├── 📁 data/                                    # Synthetic data (4 formats)
│   │   ├── 📁 excel/                               # Excel files (default)
│   │   │   ├── 📄 customers.xlsx
│   │   │   ├── 📄 purchases.xlsx
│   │   │   ├── 📄 interactions.xlsx
│   │   │   └── 📄 support_cases.xlsx
│   │   ├── 📁 supabase/                            # CSV files
│   │   │   ├── 📄 customers.csv
│   │   │   ├── 📄 purchases.csv
│   │   │   ├── 📄 interactions.csv
│   │   │   └── 📄 support_cases.csv
│   │   ├── 📁 databricks/                          # JSON files
│   │   │   ├── 📄 customers.json
│   │   │   ├── 📄 purchases.json
│   │   │   ├── 📄 interactions.json
│   │   │   └── 📄 support_cases.json
│   │   └── 📁 snowflake/                           # Parquet files
│   │       ├── 📄 customers.parquet
│   │       ├── 📄 purchases.parquet
│   │       ├── 📄 interactions.parquet
│   │       └── 📄 support_cases.parquet
│   │
│   ├── 📁 ui/                                      # Dashboard interface
│   │   ├── 📄 index.html                           # Main dashboard
│   │   └── 📁 static/                              # Static assets
│   │       └── 📄 dashboard.js                     # Dashboard JavaScript
│   │
│   ├── 📁 docs/                                    # Architecture documentation
│   │   └── 📄 architecture_flow.md                 # Mermaid diagrams
│   │
│   ├── 📁 scripts/                                 # Utility scripts
│   │   └── 📄 generate_synthetic_data.py           # Data generation
│   │
│   └── 📁 database/                                # Database files (if needed)
│
│
├── 📁 Churn-Risk-Retention-Outreach/              # ✅ Template 2: Customer Retention
│   ├── 📄 README.md                                # Complete documentation
│   ├── 📄 QUICKSTART.md                            # 5-minute setup guide
│   ├── 📄 PROJECT_SUMMARY.md                       # Project overview
│   ├── 📄 AGENT_INFO.md                            # Agent specifications
│   ├── 📄 DELIVERY_SUMMARY.md                      # Original delivery checklist
│   ├── 📄 FINAL_SUMMARY.md                         # Original completion summary
│   ├── 📄 ENHANCED_FEATURES.md                     # 🆕 New features documentation
│   ├── 📄 WHATS_NEW.md                             # 🆕 Enhancement summary
│   ├── 📄 PRESENTATION_SLIDES.md                   # 🆕 20-slide presentation deck
│   ├── 📄 COMPLETE_ENHANCEMENT_SUMMARY.md          # 🆕 Complete enhancement guide
│   ├── 📄 .env.example                             # Environment variables template
│   ├── 📄 requirements.txt                         # Python dependencies
│   ├── 📄 app.py                                   # Main Flask application (13 endpoints)
│   ├── 📄 test_demo.py                             # Demo testing script
│   ├── 📄 start_demo.bat                           # Windows startup script
│   ├── 📄 start_demo.sh                            # Mac/Linux startup script
│   │
│   ├── 📁 agents/                                  # AI Agent implementations (8 agents)
│   │   ├── 📄 base_agent.py                        # Base agent class
│   │   │
│   │   ├── 📄 churn_risk_detection_agent.py        # SENSE phase (Core)
│   │   ├── 📄 sentiment_analysis_agent.py          # 🆕 SENSE phase (Enhanced)
│   │   ├── 📄 predictive_timeline_agent.py         # 🆕 SENSE phase (Enhanced)
│   │   │
│   │   ├── 📄 retention_strategy_agent.py          # PLAN phase (Core)
│   │   ├── 📄 competitive_intelligence_agent.py    # 🆕 PLAN phase (Enhanced)
│   │   │
│   │   ├── 📄 email_generation_agent.py            # ACT phase (Core)
│   │   ├── 📄 multi_channel_agent.py               # 🆕 ACT phase (Enhanced)
│   │   │
│   │   └── 📄 outreach_optimization_agent.py       # REFLECT phase (Core)
│   │
│   ├── 📁 connectors/                              # Data source connectors
│   │   ├── 📄 base_connector.py                    # Base connector class
│   │   ├── 📄 connector_factory.py                 # Factory pattern
│   │   ├── 📄 excel_connector.py                   # Excel data source
│   │   ├── 📄 supabase_connector.py                # Supabase PostgreSQL
│   │   ├── 📄 databricks_connector.py              # Databricks Delta Lake
│   │   └── 📄 snowflake_connector.py               # Snowflake warehouse
│   │
│   ├── 📁 workflows/                               # Agent orchestration
│   │   └── 📄 churn_retention_workflow.py          # Main workflow (standard + enhanced)
│   │
│   ├── 📁 data/                                    # Synthetic data (4 formats)
│   │   ├── 📁 excel/                               # Excel files (default)
│   │   │   ├── 📄 customers.xlsx                   # 50 customers
│   │   │   ├── 📄 interactions.xlsx                # 631 interactions
│   │   │   ├── 📄 support_cases.xlsx               # 213 support cases
│   │   │   └── 📄 email_performance.xlsx           # Email metrics
│   │   ├── 📁 supabase/                            # CSV files
│   │   │   ├── 📄 customers.csv
│   │   │   ├── 📄 interactions.csv
│   │   │   ├── 📄 support_cases.csv
│   │   │   └── 📄 email_performance.csv
│   │   ├── 📁 databricks/                          # JSON files
│   │   │   ├── 📄 customers.json
│   │   │   ├── 📄 interactions.json
│   │   │   ├── 📄 support_cases.json
│   │   │   └── 📄 email_performance.json
│   │   └── 📁 snowflake/                           # Parquet files
│   │       ├── 📄 customers.parquet
│   │       ├── 📄 interactions.parquet
│   │       ├── 📄 support_cases.parquet
│   │       └── 📄 email_performance.parquet
│   │
│   ├── 📁 knowledge_base/                          # RAG knowledge base
│   │   └── 📄 policies.json                        # Compliance policies (7 policies)
│   │
│   ├── 📁 ui/                                      # Dashboard interfaces
│   │   ├── 📄 index.html                           # Standard dashboard
│   │   ├── 📄 enhanced-dashboard.html              # 🆕 Enhanced dashboard (8 agents)
│   │   └── 📁 static/                              # Static assets
│   │       ├── 📄 dashboard.js                     # Standard dashboard JS
│   │       └── 📄 enhanced-dashboard.js            # 🆕 Enhanced dashboard JS
│   │
│   ├── 📁 docs/                                    # Architecture documentation
│   │   └── 📄 architecture_flow.md                 # Mermaid diagrams (5 diagrams)
│   │
│   ├── 📁 scripts/                                 # Utility scripts
│   │   └── 📄 generate_synthetic_data.py           # Data generation
│   │
│   └── 📁 database/                                # Database files (if needed)
│
│
└── 📁 [Future Templates]/                          # Coming soon
    ├── Lead-Scoring-Qualification/
    ├── Service-Case-Routing/
    ├── Marketing-Campaign-Optimization/
    └── Sales-Forecasting/
```

---

## 📊 Statistics

### Overall Repository
- **Templates:** 2 complete, 4 planned
- **Total Files:** 100+ files
- **Total Lines of Code:** 10,000+ lines
- **Documentation:** 20+ markdown files

### Customer 360 Summaries
- **AI Agents:** 4
- **Data Files:** 16 (4 formats × 4 tables)
- **API Endpoints:** 8
- **Documentation Files:** 7
- **Lines of Code:** ~3,000

### Churn Risk Retention Outreach
- **AI Agents:** 8 (4 core + 4 enhanced)
- **Data Files:** 16 (4 formats × 4 tables)
- **API Endpoints:** 13 (8 original + 5 new)
- **Documentation Files:** 10
- **Lines of Code:** ~6,000
- **Unique Features:** 4 (Sentiment, Multi-Channel, Predictive, Competitive)

---

## 🎯 Key Directories Explained

### `/agents/`
Contains all AI agent implementations. Each agent is a specialized component that handles a specific phase of the SPAR framework (Sense, Plan, Act, Reflect).

### `/connectors/`
Data source connectors that provide flexibility to use different storage backends (Excel, Supabase, Databricks, Snowflake) without changing agent code.

### `/workflows/`
Orchestration layer that coordinates multiple agents to execute complete business processes.

### `/data/`
Synthetic data in 4 formats for demo purposes. Production deployments would connect to real data sources.

### `/ui/`
Web-based dashboard interfaces built with HTML, Tailwind CSS, and vanilla JavaScript.

### `/docs/`
Architecture diagrams and technical documentation using Mermaid for visualizations.

### `/knowledge_base/`
RAG (Retrieval-Augmented Generation) knowledge bases for policy compliance and domain knowledge.

### `/scripts/`
Utility scripts for data generation, testing, and maintenance.

---

## 🚀 Quick Navigation

### To Run Customer 360 Summaries:
```bash
cd Customer-360-Summaries
python app.py
# Open: http://localhost:5000
```

### To Run Churn Risk Retention (Standard):
```bash
cd Churn-Risk-Retention-Outreach
python app.py
# Open: http://localhost:5000
```

### To Run Churn Risk Retention (Enhanced):
```bash
cd Churn-Risk-Retention-Outreach
python app.py
# Open: http://localhost:5000/enhanced-dashboard.html
```

---

## 📚 Documentation Index

### Repository Level
- `README.md` - Main repository overview
- `FOLDER_STRUCTURE.md` - This file

### Customer 360 Summaries
- `README.md` - Complete documentation
- `QUICKSTART.md` - 5-minute setup
- `INSTALLATION_GUIDE.md` - Detailed setup
- `DEMO_GUIDE.md` - Presentation script
- `PROJECT_SUMMARY.md` - Project overview
- `AGENT_INFO.md` - Agent specifications
- `DELIVERY_SUMMARY.md` - Delivery checklist

### Churn Risk Retention Outreach
- `README.md` - Complete documentation
- `QUICKSTART.md` - 5-minute setup
- `PROJECT_SUMMARY.md` - Project overview
- `AGENT_INFO.md` - Agent specifications (8 agents)
- `DELIVERY_SUMMARY.md` - Original delivery
- `FINAL_SUMMARY.md` - Original completion
- `ENHANCED_FEATURES.md` - New features guide
- `WHATS_NEW.md` - Enhancement summary
- `PRESENTATION_SLIDES.md` - 20-slide deck
- `COMPLETE_ENHANCEMENT_SUMMARY.md` - Complete guide

---

## 🎨 File Naming Conventions

- **UPPERCASE.md** - Documentation files
- **lowercase.py** - Python source code
- **lowercase.html** - HTML files
- **lowercase.js** - JavaScript files
- **lowercase.json** - JSON data files
- **lowercase.xlsx/csv/parquet** - Data files
- **.example** - Template files (copy and rename)

---

## 🔧 Technology Stack by Directory

### `/agents/` - Python
- Microsoft AutoGen
- Azure OpenAI (optional)
- Custom business logic

### `/connectors/` - Python
- Pandas (data processing)
- Database drivers (psycopg2, snowflake-connector, etc.)
- Excel libraries (openpyxl)

### `/workflows/` - Python
- Agent orchestration
- Error handling
- Caching logic

### `/ui/` - Web Technologies
- HTML5
- Tailwind CSS
- Vanilla JavaScript
- Chart.js

### `/data/` - Multiple Formats
- Excel (.xlsx)
- CSV (.csv)
- JSON (.json)
- Parquet (.parquet)

---

**This folder structure is designed for:**
- ✅ Easy navigation
- ✅ Clear separation of concerns
- ✅ Scalability
- ✅ Maintainability
- ✅ Production readiness

**For questions about specific files or directories, refer to the README.md in each template folder.**

