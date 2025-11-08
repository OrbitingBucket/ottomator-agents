# N8N Workflows Inventory

> Comprehensive catalog of n8n workflow templates in the ottomator-agents repository

## Overview

This repository contains **28 n8n workflow JSON files** organized into specialized agent templates for various automation and AI-powered tasks.

---

## Table of Contents

- [RAG & Document-Based Agents](#rag--document-based-agents)
- [Web Search & Research Agents](#web-search--research-agents)
- [LLM Expert Agents](#llm-expert-agents)
- [YouTube Content Agents](#youtube-content-agents)
- [Development Tools & Assistants](#development-tools--assistants)
- [Specialized Domain Agents](#specialized-domain-agents)
- [Foundation Templates](#foundation-templates)
- [Architecture Patterns](#architecture-patterns)

---

## RAG & Document-Based Agents

### 1. Contextual Retrieval RAG Agent
**File:** `contextual-retrieval-n8n-agent/Contextual_Retrieval_RAG_Agent.json`

- **Purpose:** RAG system with contextual embeddings for enhanced document retrieval
- **Key Features:**
  - Automatic Google Drive document monitoring
  - Contextual embeddings generation
  - Vector store integration
  - Metadata tracking (file_id, file_title, file_url)
- **Tech Stack:** Google Drive Trigger, OpenAI Embeddings (text-embedding-3-small), Vector Store
- **Use Cases:** Knowledge base Q&A, document search, information retrieval

---

### 2. Ultimate Agentic RAG AI Agent Template
**File:** `n8n-agentic-rag-agent/Ultimate_Agentic_RAG_AI_Agent_Template.json`

- **Purpose:** Advanced RAG template combining document management with agent capabilities
- **Key Features:**
  - Automated document ingestion pipeline
  - Vector similarity search
  - Agent-based query processing
  - Conversation context management
- **Tech Stack:** Google Drive, OpenAI Chat Model, Vector Store, Agent Nodes
- **Use Cases:** Intelligent document Q&A, knowledge management systems

---

### 3. RAG AI Agent Template V5
**File:** `n8n_knowledge_graph_rag/RAG_AI_Agent_Template_V5.json`

- **Purpose:** Advanced RAG with knowledge graph capabilities
- **Key Features:**
  - Knowledge graph support
  - Semantic search
  - Automatic document processing
  - Context-aware retrieval
- **Tech Stack:** Google Drive, OpenAI Embeddings, Vector Store, Knowledge Graph
- **Use Cases:** Complex knowledge bases, research databases, enterprise search

---

### 4. RAG AI Agent Template V4 (Ultimate)
**File:** `ultimate-n8n-rag-agent/Ultimate_RAG_AI_Agent_V4.json`

- **Purpose:** Production-ready RAG template for document Q&A
- **Key Features:**
  - Document lifecycle automation
  - Metadata tagging
  - Semantic search
  - GPT-4.1-mini integration
- **Tech Stack:** Google Drive, OpenAI (GPT-4.1-mini, text-embedding-3-small), Vector Store
- **Use Cases:** Enterprise documentation, customer support knowledge bases

---

### 5. Indoor Farming Agent
**File:** `indoor-farming-agent/Indoor_Farming_Agent.json`

- **Purpose:** Domain-specific RAG expert for indoor farming knowledge
- **Key Features:**
  - Document upload and processing
  - Vector similarity search
  - Document lifecycle management
  - Domain-specific Q&A
- **Tech Stack:** OpenAI Chat Model, Embeddings, Vector Store, Supabase, Postgres Chat Memory
- **Use Cases:** Agricultural knowledge systems, specialized expertise domains

---

### 6. Open WebUI Agent Template
**File:** `n8n-openwebui-agent/Open_WebUI_Agent_Template.json`

- **Purpose:** RAG-enabled agent for OpenWebUI integration
- **Key Features:**
  - Native OpenWebUI integration
  - Dual-mode operation (RAG + web search)
  - Session-based conversations
  - Public chat interface
- **Tech Stack:** Chat Trigger, Postgres Chat Memory, RAG Agent, Web Search Tool
- **Use Cases:** OpenWebUI frontends, conversational AI interfaces

---

## Web Search & Research Agents

### 7. Advanced Web Researcher
**File:** `advanced-web-researcher/Advanced_Web_Researcher.json`

- **Purpose:** Multi-tool research agent for web searches and information synthesis
- **Key Features:**
  - Web search tool integration
  - Persistent conversation history
  - Session-based user tracking
  - Modular tool-based architecture
- **Tech Stack:** OpenAI Chat Model, Postgres Chat Memory, Execute Workflow Trigger
- **Use Cases:** Market research, competitive analysis, information gathering

---

### 8. General Research Agent
**File:** `general-researcher-agent/General_Research_Agent.json`

- **Purpose:** General-purpose research and information synthesis
- **Key Features:**
  - Google search integration
  - Relevance filtering
  - Article summarization
  - Multi-step research workflow
- **Tech Stack:** OpenAI Chat Model, HTTP Request (Google Search)
- **Use Cases:** Academic research, content research, fact-checking

---

### 9. Web Scraper Multi-Page
**File:** `multi-page-scraper-agent/Web_Scraper_Multi_Page.json`

- **Purpose:** Multi-page web scraping and content analysis
- **Key Features:**
  - Multi-page crawling
  - Content synthesis
  - Website analysis
  - Authentication support
- **Tech Stack:** Google Gemini Chat Model (2.0 Flash), Postgres Chat Memory, Website Scraping Tool
- **Use Cases:** Competitive intelligence, content aggregation, data collection

---

### 10. Content Creator (LinkedIn/X/Blog)
**File:** `linkedin-x-blog-content-creator/Content_Creator.json`

- **Purpose:** Multi-channel content creation for social media and blogs
- **Key Features:**
  - Brave Search API integration
  - Platform-specific content generation
  - Multi-LLM approach
  - Message persistence
- **Tech Stack:** Multiple OpenAI Chat Models, Brave Search API, Supabase
- **Use Cases:** Social media management, content marketing, blog automation

---

## LLM Expert Agents

### 11. N8N Expert Agent
**File:** `n8n-expert/N8N_Expert_Agent.json`

- **Purpose:** Expert system for n8n workflows and automation
- **Key Features:**
  - Workflow database integration
  - Semantic search for examples
  - Pattern recommendations
  - Best practices guidance
- **Tech Stack:** OpenAI (GPT-4o), OpenAI Embeddings, Supabase
- **Use Cases:** n8n workflow development, automation consulting

---

### 12. Local AI Expert
**File:** `local-ai-expert/Local_AI_Expert.json`

- **Purpose:** Expert on local/open-source LLMs (Ollama, Llama)
- **Key Features:**
  - Anthropic Claude Haiku (cost-efficient)
  - Local AI model expertise
  - Session-based conversations
  - Setup guidance
- **Tech Stack:** Anthropic Chat Model (Claude 3.5 Haiku), Postgres Chat Memory
- **Use Cases:** Local AI deployment, model selection, self-hosted LLM guidance

---

### 13. bolt.diy Expert
**File:** `bolt.diy-expert/bolt_diy_Expert.json`

- **Purpose:** Specialized expert on bolt.diy web development tool
- **Key Features:**
  - Documentation scraping
  - HTML content extraction
  - Tool-specific guidance
  - Real-time documentation access
- **Tech Stack:** OpenAI Chat Model, Postgres Chat Memory, HTTP Request, HTML Extraction
- **Use Cases:** bolt.diy development support, web development guidance

---

### 14. Tech Stack Expert
**File:** `tech-stack-expert/Tech_Stack_Expert.json`

- **Purpose:** Technology stack recommendation and guidance
- **Key Features:**
  - Stack analysis
  - Technology recommendations
  - Architecture guidance
- **Tech Stack:** OpenAI Chat Model, Postgres Chat Memory
- **Use Cases:** Technology selection, architecture planning, stack evaluation

---

## YouTube Content Agents

### 15. YouTube Video Summarizer
**File:** `youtube-video-summarizer/YouTube_Video_Summarizer.json`

- **Purpose:** Extract and summarize YouTube video content
- **Key Features:**
  - YouTube API integration
  - Caption/subtitle extraction
  - Language-specific retrieval (English)
  - Text conversion
- **Tech Stack:** YouTube API, HTTP Request, Caption Processing
- **Use Cases:** Video content analysis, transcript extraction, video summarization

---

### 16. YouTube Educator Plus
**File:** `youtube-educator-plus-agent/YouTube_Educator_Plus.json`

- **Purpose:** Educational content creation from YouTube videos
- **Key Features:**
  - Transcript extraction
  - Fill-in-the-blank worksheet generation
  - Quiz creation
  - Supplemental resource discovery
  - Markdown formatting
- **Tech Stack:** AI Agent, Supadata API, Web Search Tool, Resource Finder
- **Use Cases:** Educational content creation, course development, study materials

---

### 17. YouTube Agent
**File:** `n8n-youtube-agent/YouTube_Agent.json`

- **Purpose:** Comprehensive YouTube content management and analysis
- **Key Features:**
  - Multi-agent orchestration (Classifier, Summarizer, Tag Generator)
  - Content categorization
  - Metadata generation
  - Vector search integration
  - Message logging
- **Tech Stack:** OpenAI Chat Model, Supabase, Vector Store, Multiple Agent Nodes
- **Use Cases:** Content management, video cataloging, searchable video databases

---

## Development Tools & Assistants

### 18. GitHub Assistant Agent
**File:** `n8n-github-assistant/GitHub_Assistant_Agent.json`

- **Purpose:** AI assistant for GitHub repository analysis
- **Key Features:**
  - GitHub API integration
  - Repository tree parsing
  - Codebase architecture analysis
  - Conversation-based navigation
  - Minimal context window (focused analysis)
- **Tech Stack:** GitHub API, HTTP Request, Postgres Chat Memory, Code Node
- **Use Cases:** Code review, repository exploration, documentation generation

---

### 19. MCP Agent Demo
**File:** `n8n-mcp-agent/MCP_Agent_Demo.json`

- **Purpose:** Model Context Protocol (MCP) integration demonstration
- **Key Features:**
  - MCP client tool integration
  - Multiple tool providers (Brave Search, Convex)
  - Public chat interface
  - Tool discovery and execution
- **Tech Stack:** MCP Client Tools, OpenAI (GPT-4o-mini), Postgres Chat Memory, Chat Trigger
- **Use Cases:** MCP protocol integration, tool orchestration, external API integration

---

### 20. Crawl4AI Agent
**File:** `crawl4AI-agent/n8n-version/Crawl4AI_Agent.json`

- **Purpose:** Advanced web crawling with Crawl4AI service
- **Key Features:**
  - XML sitemap parsing
  - Batch processing
  - Retry logic with exponential backoff
  - Task-based crawling
  - Webhook wait patterns
- **Tech Stack:** HTTP Request, XML Parser, Loop Over Items, Crawl4AI API
- **Use Cases:** Website crawling, data extraction, content aggregation

---

## Specialized Domain Agents

### 21. Intelligent Invoice Agent
**File:** `intelligent-invoicing-agent/Intelligent_Invoice_Agent.json`

- **Purpose:** AI-powered invoice processing and analysis
- **Key Features:**
  - Invoice document processing
  - Information extraction
  - Q&A about invoices
  - Context window management (10 messages)
  - Conversation persistence
- **Tech Stack:** Postgres Chat Memory, Document Processing
- **Use Cases:** Invoice automation, accounts payable, document processing

---

### 22. Course Guider Agent
**File:** `course-guider-agent/Course_Guider_Agent.json`

- **Purpose:** Interactive learning guide and course recommendations
- **Key Features:**
  - Learning roadmap generation with timelines
  - Framework and tool recommendations
  - Structured JSON output parsing
  - Multi-stage conversation flow
  - Emoji-enhanced responses
- **Tech Stack:** Basic LLM Chain, Structured Output Parser, Supabase
- **Use Cases:** Educational planning, skill development, learning path creation

---

### 23. Reddit Small Business Researcher
**File:** `small-business-researcher/Reddit_Small_Business_Researcher.json`

- **Purpose:** Small business research focused on Reddit discussions
- **Key Features:**
  - Reddit integration
  - Small business trend analysis
  - Discussion synthesis
- **Tech Stack:** Reddit API, OpenAI Chat Model
- **Use Cases:** Market research, trend analysis, customer insights

---

### 24. Smart Select Multi-Tool Agent
**File:** `smart-select-multi-tool-agent/Smart_Select_Multi_Tool_Agent.json`

- **Purpose:** Intelligent tool selection and orchestration
- **Key Features:**
  - Dynamic tool selection
  - Multi-tool coordination
  - Context-aware routing
- **Tech Stack:** AI Agent, Multiple Tool Integrations
- **Use Cases:** Complex automation, multi-step workflows, intelligent routing

---

## Foundation Templates

### 25. Agent Nodes (7-Node Blueprint)
**File:** `7-node-agent-blueprint/7_Node_Agent_Blueprint_With_Examples.json`

- **Purpose:** Blueprint demonstrating agent node implementation
- **Key Features:**
  - Multi-LLM support (GPT-4o-mini, GPT-4.1-mini)
  - Slack integration for approvals
  - Human-in-the-loop workflows
  - Conditional routing
  - Agent orchestration patterns
- **Tech Stack:** Multiple OpenAI Chat Models, Slack, Conditional Routing
- **Use Cases:** Learning agent development, approval workflows, multi-LLM orchestration

---

### 26. Agent Node Sample Agent
**File:** `~sample-n8n-agent~/Agent_Node_Sample_Agent.json`

- **Purpose:** Minimal agent setup demonstration
- **Key Features:**
  - Basic agent architecture
  - Claude integration (Haiku)
  - Production-ready template
  - Authentication support
- **Tech Stack:** Anthropic Chat Model (Claude 3.5 Haiku), Postgres Chat Memory
- **Use Cases:** Starting point for new agents, template for simple agents

---

### 27. Base Sample Agent
**File:** `~sample-n8n-agent~/Base_Sample_Agent.json`

- **Purpose:** Foundational agent template with Supabase
- **Key Features:**
  - Message persistence pattern
  - User/AI message separation
  - Conversation history preservation
  - Supabase-native integration
- **Tech Stack:** Supabase, LLM Integration, Webhook
- **Use Cases:** Database-backed agents, conversation logging, message history

---

### 28. Python Local AI Agent
**File:** `python-local-ai-agent/n8n_local_ai_agent.json`

- **Purpose:** Python-based local AI agent implementation
- **Key Features:**
  - Python execution
  - Local AI model integration
  - Custom code execution
- **Tech Stack:** Python, Local AI Models
- **Use Cases:** Custom AI logic, local inference, Python-based workflows

---

## Architecture Patterns

### Common Components Across Workflows

#### 1. **Input Handling**
- Webhook receivers (POST endpoints)
- Chat Triggers (public interfaces)
- Execute Workflow Triggers (sub-workflows)
- Manual Triggers (testing)

#### 2. **LLM Providers**
- **OpenAI:** GPT-4o, GPT-4o-mini, GPT-4.1-mini
- **Anthropic:** Claude 3.5 Haiku, Claude Sonnet
- **Google:** Gemini 2.0 Flash

#### 3. **Memory & Persistence**
- **Postgres Chat Memory:** Conversation context (most common)
- **Supabase:** Message logging and data storage
- **Vector Stores:** Document embeddings and similarity search

#### 4. **Data Processing**
- **Prep Input/Output Fields:** Data transformation
- **Edit Fields:** Field manipulation
- **Code Nodes:** Custom logic
- **Loop Over Items:** Batch processing

#### 5. **External Integrations**
- **Google Drive:** Document monitoring and storage
- **GitHub API:** Repository analysis
- **YouTube API:** Video content access
- **Brave Search API:** Web search
- **Slack:** Notifications and approvals
- **MCP Tools:** Protocol-based tool integration

#### 6. **Embeddings & Search**
- **OpenAI Embeddings:** text-embedding-3-small (most common)
- **Vector Stores:** Similarity search
- **Default Data Loader:** Document processing

---

## Workflow Categories by Complexity

### Beginner (Simple Architecture)
1. Base Sample Agent
2. Agent Node Sample Agent
3. YouTube Video Summarizer
4. bolt.diy Expert

### Intermediate (Multi-Component)
5. Advanced Web Researcher
6. Local AI Expert
7. N8N Expert Agent
8. Content Creator
9. GitHub Assistant Agent
10. Intelligent Invoice Agent

### Advanced (Multi-Agent/Complex)
11. Ultimate Agentic RAG AI Agent Template
12. YouTube Agent (Multi-agent orchestration)
13. Course Guider Agent
14. Smart Select Multi-Tool Agent
15. MCP Agent Demo
16. YouTube Educator Plus

### Expert (Production-Ready)
17. RAG AI Agent Template V5 (Knowledge Graph)
18. Contextual Retrieval RAG Agent
19. Crawl4AI Agent
20. 7-Node Agent Blueprint

---

## Use Case Index

### Business & Enterprise
- Intelligent Invoice Agent
- Small Business Researcher
- Content Creator
- GitHub Assistant

### Education & Learning
- Course Guider Agent
- YouTube Educator Plus
- YouTube Video Summarizer

### Research & Analysis
- Advanced Web Researcher
- General Research Agent
- Web Scraper Multi-Page
- GitHub Assistant Agent

### Knowledge Management
- RAG AI Agent Templates (V4, V5, Ultimate, Contextual)
- Indoor Farming Agent
- Open WebUI Agent

### Content & Media
- YouTube Agent
- Content Creator
- YouTube Educator Plus
- YouTube Video Summarizer

### Development & Technical
- N8N Expert Agent
- Local AI Expert
- bolt.diy Expert
- Tech Stack Expert
- MCP Agent Demo

---

## Technology Stack Summary

### LLM Models Used
- **OpenAI GPT-4o:** 5 workflows
- **OpenAI GPT-4o-mini:** 8 workflows
- **OpenAI GPT-4.1-mini:** 3 workflows
- **Anthropic Claude 3.5 Haiku:** 3 workflows
- **Google Gemini 2.0 Flash:** 2 workflows

### Embedding Models
- **OpenAI text-embedding-3-small:** 10+ workflows

### Data Stores
- **Postgres Chat Memory:** 20+ workflows
- **Supabase:** 15+ workflows
- **Vector Stores:** 8+ workflows

### External APIs
- Google Drive API
- GitHub API
- YouTube API
- Brave Search API
- Slack API
- Reddit API
- Crawl4AI API

---

## Quick Start Guide

### For RAG Applications
Start with: **RAG AI Agent Template V4** or **Open WebUI Agent Template**

### For Web Research
Start with: **Advanced Web Researcher** or **General Research Agent**

### For YouTube Content
Start with: **YouTube Video Summarizer** or **YouTube Agent**

### For Learning n8n Agents
Start with: **Base Sample Agent** → **Agent Node Sample Agent** → **7-Node Agent Blueprint**

### For Domain Experts
Start with: **N8N Expert Agent** or **Local AI Expert** (customize for your domain)

---

## Repository Statistics

- **Total Workflows:** 28
- **RAG-based:** 6
- **Research/Web Search:** 4
- **YouTube-related:** 3
- **Expert Systems:** 4
- **Foundation Templates:** 4
- **Specialized:** 7

---

## Contributing

When adding new workflows to this repository:

1. Follow the established naming convention: `Feature_Name_Agent.json`
2. Include clear node descriptions
3. Add comments for complex logic
4. Update this inventory document
5. Ensure proper error handling
6. Use environment variables for credentials

---

## License & Attribution

All workflows in this repository are provided as templates for n8n automation and AI agent development.

---

**Last Updated:** 2025-11-08
**Maintained By:** Ottomator Agents Repository
