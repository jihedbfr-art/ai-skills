<p align="center">
  <img src="assets/jihedailabs-logo.svg" width="180" alt="Logo JihedAiLabs" />
</p>

<h1 align="center">AI Engineering Skills Library</h1>

<p align="center">
  <b>48 fiches pour construire des agents LLM, des pipelines RAG et des intégrations MCP — écrites pour qu'un ingénieur backend ou un agent de code puissent l'une comme l'autre les exécuter telles quelles.</b>
</p>

<p align="center">
  <a href="README.md">🇬🇧 Read in English</a> •
  <a href="#utiliser-une-fiche">Utiliser une fiche</a> •
  <a href="#-architecture--domaines">Architecture</a> •
  <a href="#-conventions">Conventions</a> •
  <a href="#-licence">Licence</a>
</p>

---

## Pourquoi ce dépôt existe

La plupart des contenus d'ingénierie IA en ligne s'arrêtent à « voici comment fonctionne le RAG » ou « voici une démo LangChain ». Ils précisent rarement ce que coûte une stratégie de chunking en tokens, quelle approche de reranking survit à un vrai budget de latence, ou comment câbler le même pattern dans un backend Spring AI plutôt que dans un notebook Python.

Chaque fiche ici s'adresse à quelqu'un qui sait déjà ce qu'est un LLM et qui a besoin de la décision de production : quelle taille de chunk, quel index, quel garde-fou, à quel coût en tokens et en latence — avec la version de bibliothèque cible épinglée pour que le conseil ne se périme pas en silence.

## Utiliser une fiche

**En tant qu'humain.** Ouvrez le `SKILL.md` du domaine qui vous intéresse, lisez le contexte architectural, et vérifiez les versions de bibliothèque épinglées avant de l'appliquer — la surface d'API des LLM évolue assez vite pour qu'un conseil non daté vieillisse mal.

**Avec la CLI `skills`** (Node.js requis). La première commande montre ce que contient le dépôt, la seconde installe une skill dans votre projet :

```bash
npx skills add jihedbfr-art/ai-skills --list
npx skills add jihedbfr-art/ai-skills --skill hybrid-search-bm25-vector-pgvector
```

Remplacez `hybrid-search-bm25-vector-pgvector` par n'importe quel nom de la liste. La CLI demande pour quel assistant l'installer.

**En tant que skill d'agent.** Chaque dossier de fiche suit la convention `SKILL.md` prise en charge par plusieurs assistants de code agentiques : un bloc YAML en frontmatter (`name`, `description`, `audience`, `requires`) suivi des instructions dans le corps. Copiez celles dont vous avez besoin dans le répertoire de skills de votre assistant :

```bash
cp -r skills/03-rag-architectures/hybrid-search-bm25-vector-pgvector ~/.config/agent-skills/
```

Le champ `description` du frontmatter est ce que l'assistant compare pour choisir la fiche : il est donc rédigé comme une phrase déclencheuse, pas comme un titre.

---

## 🏗️ Architecture & Domaines

```text
ai-skills/
├── 01-llm-foundations-and-models/     # Sélection des modèles, optimisation du contexte, quantification & calculs de tokens
├── 02-prompt-and-context-engineering/# Few-shot, Chain-of-Thought, ReAct, délimiteurs XML & compression de contexte
├── 03-rag-architectures/              # Stratégies de découpage (chunking), recherche hybride, reranking par cross-encoder & GraphRAG
├── 04-agentic-workflows/              # Orchestration mono/multi-agents, boucles de supervision, réflexion & appels d'outils parallèles
├── 05-mcp-protocol-and-tools/         # Serveurs Model Context Protocol (MCP), transports stdio/SSE & schémas d'outils
├── 06-spring-ai-integration/          # Spring AI ChatClient, Advisors, Tool Calling `@Bean` & intégration PGVector
├── 07-vector-databases-and-embeddings/# Modèles d'embeddings, indexation HNSW, tuning PGVector & métriques de similitude
├── 08-ai-security-and-guardrails/     # Défense contre le prompt injection, masquage PII, prévention de fuite de secrets & rate limits
├── 09-evaluations-and-observability/  # Métriques RAGAS, LLM-as-a-judge comparatif, tests de non-régression & traçage OpenTelemetry
├── 10-coding-agents-and-workflow/     # Flux de travail des agents de code, conformité Git-human & refactoring
├── 11-custom-mcp-development/         # Création de serveurs MCP en Python/TS, providers de ressources et outils sur-mesure
├── 12-low-code-ai-workflows/          # Workflows n8n, Flowise, Dify, orchestration visuelle d'agents et pipelines
├── 13-ai-ux-and-frontend/             # Interfaces génératives, Claude artifacts, v0.dev, et UX orientée agent
├── 14-multimedia-and-generation/      # Serveurs MCP Vidéo/Audio, automatisation PPTX, agents multimodaux Sora/Runway
└── 15-frontier-models-and-trends/     # Comparatifs de modèles de raisonnement, budgets de compute à l'inférence & contexte géant
```

---

## 📋 Matrice des Domaines

| Domaine | Skills | Thème Principal | Sujets Couverts |
| :--- | :---: | :--- | :--- |
| **01. LLM Foundations** | 5 | Modèles & Économie | Calculs de tokenization, dégradation du contexte, quantification (GGUF/AWQ), coûts API, exécution locale avec Ollama, coût en tokens d'une image GPT-4o, context caching Gemini |
| **02. Prompt & Context Eng.** | 2 | Optimisation de Prompt | Architecture du prompt système, délimiteurs XML, ReAct, troncature de contexte |
| **03. RAG Architectures** | 5 | Recherche Avancée | Chunking sémantique, hybride BM25 + Vector, reranking cross-encoder, GraphRAG, récupération parent-enfant |
| **04. Agentic Workflows** | 8 | Orchestration Multi-Agents | Persistance de graphe d'état, pattern supervisor, réflexion, outils parallèles, composition LCEL, grounding Gemini, passage de relais de triage, routage heuristique entre modèles |
| **05. MCP & Tooling** | 2 | Spécification Protocole | Serveur MCP, transport stdio/SSE, schémas d'outils JSON-Schema |
| **06. Spring AI Integration** | 4 | IA Java Entreprise | API fluide `ChatClient`, chaîne d'Advisors, Spring Data PGVector, Tool Calling `@Bean`, providers OpenAI et Anthropic, sorties structurées `BeanOutputConverter` |
| **07. Vector DB & Embeddings**| 3 | Optimisation Stockage | Compromis dimensionnels d'embeddings, indexation HNSW, Cosine vs Produit Scalaire, collections persistantes ChromaDB |
| **08. AI Security** | 3 | Sécurité & Garde-Fous | Prompt injection indirect, assainissement de sortie, masquage PII, rate-limiting, OWASP Top 10 des applications LLM |
| **09. Evals & Observabilité** | 5 | Qualité & Métriques | RAGAS, LLM-as-judge comparatif, jeu de données étalon (CI), spans OpenTelemetry, traçage LangSmith |
| **10. Coding Agents** | 2 | Productivité Développeur | Flux d'agents autonomes, hygiène des commits Git, génération de tests |
| **11. Custom MCP** | 2 | Extension de Contexte | Création de serveur MCP Python/TS, APIs personnalisées, routage SSE/stdio, un serveur MCP sur PostgreSQL avec Spring AI |
| **12. Low-Code AI** | 1 | Workflows Visuels | Orchestration n8n, pipelines Dify, logique de branchement |
| **13. AI UX & Frontend** | 1 | Interfaces Génératives | Claude artifacts, UI v0.dev, rendu de composants en streaming |
| **14. Multimedia AI** | 1 | Contenu Enrichi | Flux vidéo Sora, automatisation PPTX, synthèse audio |
| **15. Frontier Models** | 4 | Évaluation & Coût des Modèles | Comparatifs de capacités entre modèles de raisonnement, budgets de compute, budgets de raisonnement étendu, prompter un raisonneur entraîné par renforcement |

---

## 📐 Conventions & Engagements

Chaque fiche de ce dépôt respecte 4 contraintes d'ingénierie strictes :

1. **Estimation des Coûts et Latences** : Chaque technique précise son impact en consommation de tokens, sa pénalité de latence (TTFT / TBT) et sa complexité de maintenance.
2. **Versionnage des APIs** : Toutes les bibliothèques citées (Spring AI, LangChain, Anthropic SDK, OpenAI SDK) mentionnent explicitement leur version cible.
3. **Zéro Contenu Superflu** : Chaque domaine croît vers un plafond de **5 skills à fort impact** — une fiche n'est ajoutée que si elle couvre un pattern réellement distinct, jamais pour gonfler le compteur.
4. **Zéro Trace d'IA** : L'ensemble de la documentation adopte une voix technique naturelle et rigoureuse ancrée dans l'expérience du terrain.

---

## 📄 Licence

Distribué sous licence **MIT**. Conçu & entretenu par **Jihed Ben Arfa**.
