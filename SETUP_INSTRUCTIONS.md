# NAIOM Multi-Agent Platform - Setup Instructions

## Quick Start (5 minutes)

### 1. Clone the Repository
```bash
git clone https://github.com/mehdi-levay/naiom-multi-agent.git
cd naiom-multi-agent
```

### 2. Configure Environment
```bash
cp .env.example .env
# Edit .env and add your API keys
viCode .env
```

### 3. Prerequisites
- Python 3.9+
- Node.js 18+
- npm or yarn

### 4. Install Dependencies

**Backend (Python)**
```bash
pip install -r requirements.txt
```

**Dashboard (Next.js)**
```bash
cd dashboard
npm install
```

### 5. Run the Platform

**Terminal 1 - Backend API**
```bash
python -m uvicorn api:app --port 8000 --reload
```

**Terminal 2 - Dashboard**
```bash
cd dashboard
npm run dev
```

Access dashboard: http://localhost:3000

---

## Architecture Overview

```
Orchestrator (Claude Code)
     |
          +--- Strategist (Opus)    --> briefs/
               +--- Creator (Sonnet)      --> content/
                    +--- Designer (Sonnet)     --> prompts-images/
                         +--- Analyst (Opus)        --> analytics/
                              +--- Presenter (Sonnet)    --> decks/
                              ```

                              ---

                              ## Key Files

                              - **CLAUDE.md** - Orchestrator specification
                              - **.claude/agents/** - Agent specifications
                              - **.env.example** - API keys template
                              - **api/** - Python backend stubs
                              - **dashboard/** - Next.js frontend

                              ---

                              ## Using the Platform

                              ### Via API (Recommended)

                              **Start a campaign:**
                              ```bash
                              curl -X POST http://localhost:8000/campaigns/start \
                                -H "Content-Type: application/json" \
                                  -d '{
                                      "client": "example-client",
                                          "campaign": "Q3-product-launch",
                                              "objective": "Drive awareness for new AI tool"
                                                }'
                                                ```

                                                ### Via Dashboard

                                                1. Open http://localhost:3000
                                                2. Select client from dropdown
                                                3. Click "+New Campaign"
                                                4. Enter campaign details
                                                5. Workflow runs automatically

                                                ---

                                                ## Agent Responsibilities

                                                ### Strategist
                                                - Analyzes market niche
                                                - Creates ideal customer profile (ICP)
                                                - Produces strategic brief using StoryBrand, JTBD, VPC

                                                ### Creator
                                                - Writes LinkedIn posts (long + carousel)
                                                - Scripts Reels, TikTok, YouTube videos
                                                - Uses AIDA, PAS, BAB, Hook-Story-Offer frameworks

                                                ### Designer  
                                                - Generates image prompts for Midjourney, Gemini, Ideogram
                                                - Supports all formats (1:1, 9:16, 16:9, 4:5)
                                                - Validates readability and brand compliance

                                                ### Analyst
                                                - Reads platform analytics (LinkedIn, YouTube, Instagram, TikTok)
                                                - Produces performance report vs baseline
                                                - Creates 30-day optimization plan (SMART goals)

                                                ### Presenter
                                                - Converts briefs/analytics into slide decks
                                                - Uses SCQA, Minto Pyramid, Before/After/Bridge structures
                                                - Exports PDF with NAIOM branding

                                                ---

                                                ## Workflow: Campaign Start to Finish

                                                **Day 0**
                                                1. User submits campaign objective
                                                2. Strategist produces brief (5-10 min)
                                                3. Creator produces 3-5 content pieces (10-15 min)
                                                4. Designer generates visual prompts (5 min)
                                                5. Presenter creates deck + PDF (10 min)

                                                **Days 1-28**
                                                - Content published to platforms
                                                - Analytics collected

                                                **Day 30**
                                                - Analyst runs analytics report
                                                - 30-day optimization plan generated
                                                - Recommendations shared with client

                                                ---

                                                ## API Endpoints (FastAPI)

                                                | Endpoint | Method | Purpose |
                                                |----------|--------|----------|
                                                | `/campaigns/start` | POST | Initiate campaign |
                                                | `/briefs/{client}` | GET | Retrieve strategic brief |
                                                | `/content/{client}/{campaign}` | GET | Get all content pieces |
                                                | `/analytics/{campaign}/report` | GET | Get performance report |
                                                | `/analytics/{campaign}/plan-30d` | GET | Get optimization plan |
                                                | `/decks/{campaign}/export` | GET | Export deck as PDF |

                                                ---

                                                ## Troubleshooting

                                                ### Issue: "API key not found"
                                                - Verify .env file has correct keys
                                                - Check ANTHROPIC_API_KEY is set

                                                ### Issue: "Dashboard won't connect to API"
                                                - Ensure backend is running on port 8000
                                                - Check API_URL in .env

                                                ### Issue: "Image generation fails"
                                                - Verify image generation API keys (Midjourney, Gemini, Ideogram)
                                                - Check ENABLE_IMAGE_GENERATION=true in .env

                                                ---

                                                ## Next Steps

                                                1. Create a client profile: `clients/{client_name}/brand.md`
                                                2. Define ICP: `clients/{client_name}/icp.md`
                                                3. Launch your first campaign via Dashboard
                                                4. Monitor analytics in 30 days

                                                ---

                                                **Questions?** Check CLAUDE.md for architecture details or individual agent specs in `.claude/agents/`
                                                
