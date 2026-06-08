# NAIOM Multi-Agent Marketing Platform
# Orchestrateur Claude - Architecture Racine

## Architecture Générale

```
                    CLAUDE CODE (Opus 4.7)
                                        ↓ ↓ ↓ ↓ ↓
                                                OPUS        SONNET      SONNET      OPUS        SONNET
                                                      Stratège    Créateur    Designer    Analyste   Présentateur
                                                              ↓           ↓           ↓           ↓           ↓
                                                                    briefs/    content/   prompts-    analytics/   decks/
                                                                                               images/
                                                                                               ```

                                                                                               ## Convention Critique : Frontmatter YAML

                                                                                               Chaque livrable DOIT inclure un frontmatter YAML :

                                                                                               ```yaml
                                                                                               ---
                                                                                               client: {client_name}
                                                                                               campaign: {campaign_name}
                                                                                               agent: {agent_name}
                                                                                               date: {YYYY-MM-DD}
                                                                                               version: {x.y.z}
                                                                                               status: {draft|review|approved|delivered}
                                                                                               ---
                                                                                               ```

                                                                                               ## Arborescence Obligatoire

                                                                                               ```
                                                                                               naiom-platform/
                                                                                               ├── CLAUDE.md                    # Ce fichier - orchestrateur racine
                                                                                               ├── .claude/
                                                                                               │   ├── agents/
                                                                                               │   │   ├── strategist.md
                                                                                               │   │   ├── creator.md
                                                                                               │   │   ├── designer.md
                                                                                               │   │   ├── analyst.md
                                                                                               │   │   ├── presenter.md
                                                                                               │   │   ├── gmail_agent.md
                                                                                               │   │   ├── fireflies_agent.md
                                                                                               │   │   └── cv_agent.md
                                                                                               │   ├── commands/
                                                                                               │   │   ├── brief.md
                                                                                               │   │   ├── post.md
                                                                                               │   │   ├── visuel.md
                                                                                               │   │   ├── analyse.md
                                                                                               │   │   ├── deck.md
                                                                                               │   │   └── campagne.md
                                                                                               │   └── tools/
                                                                                               │       └── common.md
                                                                                               ├── clients/
                                                                                               │   └── {client_name}/
                                                                                               │       ├── brand.md            # Directives marque
                                                                                               │       ├── icp.md              # Ideal Customer Profile
                                                                                               │       └── historique.md       # Historique & contexte
                                                                                               ├── briefs/
                                                                                               ├── content/
                                                                                               ├── prompts-images/
                                                                                               ├── analytics/
                                                                                               ├── decks/
                                                                                               ├── api/
                                                                                               │   ├── linkedin.py
                                                                                               │   ├── youtube.py
                                                                                               │   ├── instagram.py
                                                                                               │   ├── tiktok.py
                                                                                               │   ├── canva.py
                                                                                               │   ├── gemini.py
                                                                                               │   ├── ideogram.py
                                                                                               │   ├── midjourney.py
                                                                                               │   └── _common.py
                                                                                               ├── dashboard/
                                                                                               │   ├── package.json
                                                                                               │   ├── next.config.js
                                                                                               │   └── src/
                                                                                               ├── .env.example
                                                                                               ├── requirements.txt
                                                                                               └── README.md
                                                                                               ```

                                                                                               ## Rôles des Agents

                                                                                               ### 1. STRATÈGE (Claude Opus)
                                                                                               - **Mission** : Analyse, positionnement, brief
                                                                                               - **Frameworks** : StoryBrand, JTBD, Value Proposition Canvas, Blue Ocean
                                                                                               - **Outils** : Read, Write, WebSearch, WebFetch, Grep
                                                                                               - **Livrable** : `briefs/{date}-{client}-{campaign}.md`
                                                                                               - **Règle Critique** : Lit `clients/{client}/brand.md` avant production

                                                                                               ### 2. CRÉATEUR (Claude Sonnet)
                                                                                               - **Mission** : Rédaction copy & scripts
                                                                                               - **Formats** : LinkedIn (long, carrousel), Reels IG, TikTok, YouTube (long & short)
                                                                                               - **Frameworks** : AIDA, PAS, BAB, Hook-Story-Offer, FAB, 4Cs
                                                                                               - **Livrable** : `content/{date}-{client}-{format}-{slug}.md`
                                                                                               - **Règle** : 2 variantes de hook minimum, hook ≤ 10 mots pour Reels

                                                                                               ### 3. DESIGNER (Claude Sonnet)
                                                                                               - **Mission** : Génération de prompts images
                                                                                               - **Outils** : Midjourney, Gemini (Imagen), Ideogram
                                                                                               - **Formats** : 1:1, 9:16, 16:9, 4:5
                                                                                               - **Livrable** : `prompts-images/{date}-{client}-{campaign}.md`
                                                                                               - **Règle** : Signale quand texte risque d'être illisible

                                                                                               ### 4. ANALYSTE (Claude Opus)
                                                                                               - **Mission** : Analytics & optimisation 30j
                                                                                               - **Données** : LinkedIn, YouTube, Instagram, TikTok exports
                                                                                               - **Livrables** : `rapport-{période}.md` + `plan-optim-30j.md`
                                                                                               - **Règle Critique** : Aucune métrique fabriquée. "Donnée manquante" est valide.

                                                                                               ### 5. PRÉSENTATEUR (Claude Sonnet)
                                                                                               - **Mission** : Deck slides & PDFs
                                                                                               - **Structures** : SCQA, Pyramide Minto, Before/After/Bridge, 5-slide pitch
                                                                                               - **Livrable** : `decks/{date}-{client}-{sujet}.md` + PDF (Puppeteer)
                                                                                               - **Règle** : 30% min slides avec schéma visuel

                                                                                               ## Workflow Campagne End-to-End

                                                                                               ### Étape 1 : Stratège
                                                                                               ```
                                                                                               Input  → Objectif campagne
                                                                                               Output → briefs/{date}-{client}-{campaign}.md
                                                                                               ```

                                                                                               ### Étape 2 : Créateur
                                                                                               ```
                                                                                               Input  → brief du Stratège
                                                                                               Output → 3-5 pièces contenu en content/
                                                                                               ```

                                                                                               ### Étape 3 : Designer
                                                                                               ```
                                                                                               Input  → brief + contenu
                                                                                               Output → prompts images en prompts-images/
                                                                                               ```

                                                                                               ### Étape 4 : Présentateur
                                                                                               ```
                                                                                               Input  → brief + contenu + prompts
                                                                                               Output → deck en decks/ + PDF généré
                                                                                               ```

                                                                                               ### Étape 5 (J+30) : Analyste
                                                                                               ```
                                                                                               Input  → analytics post-lancement
                                                                                               Output → rapport + plan 30j en analytics/
                                                                                               ```

                                                                                               ## Garde-Fous Transversaux

                                                                                               1. **Lecture obligatoire** : Chaque agent lit `clients/{client}/brand.md` avant production
                                                                                               2. **Violations = Re-production** : Jargon banni, palette imposée, tutoiement/vouvoiement ne sont pas négociables
                                                                                               3. **Cadence réaliste** : Une campagne complète se boucle en 25-40 min machine (3-5j en agence)

                                                                                               ## Stack Technique

                                                                                               | Composant | Rôle | Tech |
                                                                                               |-----------|------|------|
                                                                                               | Orchestrateur | Route & consolide | Claude Code (Opus 4.7) |
                                                                                               | Sous-agents | Production métier | Opus/Sonnet 4.6 |
                                                                                               | Slash commands | UX rapide | /brief /post /visuel /analyse /deck /campagne |
                                                                                               | Dashboard | Visualisation | Next.js 16 + React 19 |
                                                                                               | Backend APIs | Intégrations | FastAPI (port 8000) |
                                                                                               | Export PDF | Decks → PDF | Puppeteer + Chromium |
                                                                                               | Design System | UI | Tailwind CSS 4 + NAIOM palette |

                                                                                               ## Économie Unitaire

                                                                                               | Livrable | Coût API |
                                                                                               |----------|----------|
                                                                                               | Brief stratégique | ~0,80€ |
                                                                                               | Post LinkedIn | ~0,08€ |
                                                                                               | Carrousel 8 slides | ~0,18€ |
                                                                                               | Pack 11 prompts | ~0,13€ |
                                                                                               | Deck 10 slides | ~0,22€ |
                                                                                               | Rapport analytics | ~2,00€ |
                                                                                               | **Campagne complète** | **~4€** |

                                                                                               ## Démarrage

                                                                                               1. Cloner le repo
                                                                                               2. Créer `.env` depuis `.env.example`
                                                                                               3. Ajouter clés API (Anthropic, LinkedIn, YouTube, etc.)
                                                                                               4. `npm install` dans /dashboard
                                                                                               5. `pip install -r requirements.txt`
                                                                                               6. `npm run dev` (dashboard) + `python -m uvicorn api:app --port 8000`

                                                                                               ---

                                                                                               **CTO Note** : La vraie valeur, ce n'est pas l'agent. C'est l'architecture.
                                                                                               Une chaîne où chaque rôle est explicite, chaque livrable a un dossier, chaque décision est traçable.
                                                                                               
