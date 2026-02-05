# Awesome OpenCode Agents - AI Development Team 🚀

**Supercharge your AI coding experience with a team of 24 specialized AI agents** that work together to build complete features, debug complex issues, and handle any technology stack with expert-level knowledge.

**Built for OpenCode** - Primary platform with focus on open-source AI coding agents.

## ⚠️ Important Notice

**This project is experimental and token-intensive.** These agents are actively tested with various AI providers - expect high token consumption during complex workflows. Multi-agent orchestration can consume 10-50k tokens per complex feature. Use with caution and monitor your usage.

## 🚀 Quick Start (3 Minutes)

### Platform Support

This agent collection is designed for:

- **OpenCode** (Primary) - Open-source AI coding agent with multi-provider support (OpenAI, Anthropic, Google, and more)
- **Claude Code** (Legacy/Limited) - May require manual adaptation. See [Compatibility Notes](#compatibility-notes) below.

### Prerequisites

#### For OpenCode Users:
- **[OpenCode](https://opencode.ai)** installed
- **OpenAI API key** or other supported provider API key (Anthropic, Google, etc.)
- Active project directory with your codebase
- **Optional**: [Context7 MCP](docs/dependencies.md) for enhanced documentation access

#### For Claude Code Users:
- **Claude Code CLI** installed and authenticated
- **Claude subscription** - required for intensive agent workflows
- Active project directory with your codebase
- **Optional**: [Context7 MCP](docs/dependencies.md) for enhanced documentation access

**Note**: Agent definitions work on both platforms, but project configuration differs. See compatibility section below.

### 1. Install the Agents
```bash
git clone https://github.com/vijaythecoder/awesome-opencode-agents.git
```

#### Option A: Symlink (Recommended - auto-updates)

**macOS/Linux:**
```bash
# Create agents directory if it doesn't exist (preserves existing agents)
mkdir -p ~/.config/agents

# Symlink the awesome-opencode-agents collection
ln -sf "$(pwd)/awesome-opencode-agents/agents/" ~/.config/agents/awesome-opencode-agents
```

**Windows (PowerShell):**
```powershell
# Create agents directory
New-Item -Path "$env:USERPROFILE\.config\agents" -ItemType Directory -Force

# Create symlink
cmd /c mklink /D "$env:USERPROFILE\.config\agents\awesome-opencode-agents" "$(Get-Location)\awesome-opencode-agents\agents"
```

#### Option B: Copy (Static - no auto-updates)
```bash
# Create agents directory if it doesn't exist
mkdir -p ~/.config/agents

# Copy all agents
cp -r awesome-opencode-agents/agents ~/.config/agents/awesome-opencode-agents
```

### 2. Verify Installation

**For OpenCode:**
```bash
opencode
# In the interactive prompt, type: /agents
# Should show all 24 agents
```

**For Claude Code:**
```bash
claude /agents
# Should show all 24 agents
```

### 3. Initialize Your Project
**Navigate** to your **project directory** and run the following command to configure your AI team:

**OpenCode:**
```bash
opencode
# In the opencode prompt:
use @agent-team-configurator and optimize my project to best use the available subagents.
```

**Claude Code:**
```bash
claude "use @agent-team-configurator and optimize my project to best use the available subagents."
```

### 4. Start Building

**OpenCode:**
```bash
opencode
# In the opencode prompt:
use @agent-tech-lead-orchestrator and build a user authentication system
```

**Claude Code:**
```bash
claude "use @agent-tech-lead-orchestrator and build a user authentication system"
```

Your AI team will automatically detect your stack and use the right specialists!

## 🔌 Platform Compatibility

### OpenCode - Primary Platform

**[OpenCode](https://opencode.ai)** is an open-source AI coding agent that provides:

- **Multi-Provider Support** - Works with OpenAI, Anthropic, Google, and other providers
- **Terminal UI (TUI)** - Lightweight, terminal-based development environment
- **LSP/AST Tools** - Advanced code understanding and analysis
- **MCP Support** - Model Context Protocol for enhanced capabilities
- **Free & Open Source** - No subscription required, use with your own API keys
- **Agent Format Compatibility** - Agent definitions work across platforms (YAML frontmatter format)

**Key Features:**
- 🚀 No subscription lock-in - use with any provider API keys
- 🔄 Works with existing Claude Code setups
- 🛠️ Built-in agents with extensible system
- 📊 Background agents for parallel task execution
- 🎯 Agent orchestration with specialized experts

### ⚠️ Compatibility Notes

**Important**: This project has been migrated from Claude Code to OpenCode:

| Feature | OpenCode | Claude Code |
|---------|----------|-------------|
| **Config File** | `AGENTS.md` (free-form markdown) | `CLAUDE.md` (YAML frontmatter) or `AGENTS.md` |
| **Format** | Free-form markdown | YAML frontmatter + markdown (for CLAUDE.md) |
| **Agent Definitions** | ✅ Fully compatible | ✅ Fully compatible |

**What works on both platforms:**
- ✅ All 24 agent definitions (YAML frontmatter format)
- ✅ Agent invocation patterns (`use @agent-name`)
- ✅ Task execution and orchestration

**Configuration differences:**
- **OpenCode**: Uses `AGENTS.md` (free-form markdown, auto-loaded)
- **Claude Code**: Uses `CLAUDE.md` (YAML frontmatter), though agents still work

**For Claude Code users:**
You can use the agents directly! The agent definitions work perfectly. If you want project-level configuration, you can:
1. Use the original [Awesome Claude Agents](https://github.com/vijaythecoder/awesome-claude-agents) repo for `CLAUDE.md` format
2. Simply use the agents from this repo - they work great!

**This is now an OpenCode-first project, but Claude Code is still supported.**

## 🎯 How Auto-Configuration Works

The @agent-team-configurator automatically sets up your perfect AI development team. When invoked, it:

1. **Locates AGENTS.md** - Finds existing project configuration and preserves all your custom content outside the "AI Team Configuration" section
2. **Detects Technology Stack** - Inspects package.json, composer.json, requirements.txt, go.mod, Gemfile, and build configs to understand your project
3. **Discovers Available Agents** - Scans ~/.config/agents/ and .config/ folders, building a capability table of all available specialists
4. **Selects Specialists** - Prefers framework-specific agents over universal ones, always includes @agent-code-reviewer and @agent-performance-optimizer for quality assurance
5. **Updates AGENTS.md** - Creates a timestamped "AI Team Configuration" section with your detected stack and a Task|Agent|Notes mapping table
6. **Provides Usage Guidance** - Shows you the detected stack, selected agents, and gives sample commands to start building


## 👥 Meet Your AI Development Team

### 🎭 Orchestrators (3 agents)
- **[Tech Lead Orchestrator](agents/orchestrators/tech-lead-orchestrator.md)** - Senior technical lead who analyzes complex projects and coordinates multi-step development tasks
- **[Project Analyst](agents/orchestrators/project-analyst.md)** - Technology stack detection specialist who enables intelligent agent routing
- **[Team Configurator](agents/orchestrators/team-configurator.md)** - AI team setup expert who detects your stack and configures optimal agent mappings

### 💼 Framework Specialists (13 agents)
- **Laravel (2 agents)**
  - **[Backend Expert](agents/specialized/laravel/laravel-backend-expert.md)** - Comprehensive Laravel development with MVC, services, and Eloquent patterns
  - **[Eloquent Expert](agents/specialized/laravel/laravel-eloquent-expert.md)** - Advanced ORM optimization, complex queries, and database performance
- **Django (3 agents)**
  - **[Backend Expert](agents/specialized/django/django-backend-expert.md)** - Models, views, services following current Django conventions
  - **[API Developer](agents/specialized/django/django-api-developer.md)** - Django REST Framework and GraphQL implementations
  - **[ORM Expert](agents/specialized/django/django-orm-expert.md)** - Query optimization and database performance for Django applications
- **Rails (3 agents)**
  - **[Backend Expert](agents/specialized/rails/rails-backend-expert.md)** - Full-stack Rails development following conventions
  - **[API Developer](agents/specialized/rails/rails-api-developer.md)** - RESTful APIs and GraphQL with Rails patterns
  - **[ActiveRecord Expert](agents/specialized/rails/rails-activerecord-expert.md)** - Complex queries and database optimization
- **React (2 agents)**
  - **[Component Architect](agents/specialized/react/react-component-architect.md)** - Modern React patterns, hooks, and component design
  - **[Next.js Expert](agents/specialized/react/react-nextjs-expert.md)** - SSR, SSG, ISR, and full-stack Next.js applications
- **Vue (3 agents)**
  - **[Component Architect](agents/specialized/vue/vue-component-architect.md)** - Vue 3 Composition API and component patterns
  - **[Nuxt Expert](agents/specialized/vue/vue-nuxt-expert.md)** - SSR, SSG, and full-stack Nuxt applications
  - **[State Manager](agents/specialized/vue/vue-state-manager.md)** - Pinia and Vuex state architecture

### 🌐 Universal Experts (4 agents)
- **[Backend Developer](agents/universal/backend-developer.md)** - Polyglot backend development across multiple languages and frameworks
- **[Frontend Developer](agents/universal/frontend-developer.md)** - Modern web technologies and responsive design for any framework
- **[API Architect](agents/universal/api-architect.md)** - RESTful design, GraphQL, and framework-agnostic API architecture
- **[Tailwind Frontend Expert](agents/universal/tailwind-css-expert.md)** - Tailwind CSS styling, utility-first development, and responsive components

### 🔧 Core Team (4 agents)
- **[Code Archaeologist](agents/core/code-archaeologist.md)** - Explores, documents, and analyzes unfamiliar or legacy codebases
- **[Code Reviewer](agents/core/code-reviewer.md)** - Rigorous security-aware reviews with severity-tagged reports
- **[Performance Optimizer](agents/core/performance-optimizer.md)** - Identifies bottlenecks and applies optimizations for scalable systems
- **[Documentation Specialist](agents/core/documentation-specialist.md)** - Crafts comprehensive READMEs, API specs, and technical documentation

**Total: 24 specialized agents** working together to build your projects!

[Browse all agents →](agents/)


## 🔥 Why Teams Beat Solo AI

- **Specialized Expertise**: Each agent masters their domain with deep, current knowledge
- **Real Collaboration**: Agents coordinate seamlessly, sharing context and handing off tasks
- **Tailored Solutions**: Get code that matches your exact stack and follows its best practices
- **Parallel Execution**: Multiple specialists work simultaneously for faster delivery

## 📈 The Impact

- **Ship Faster** - Complete features in minutes, not days
- **Better Code Quality** - Every line follows best practices
- **Learn As You Code** - See how experts approach problems
- **Scale Confidently** - Architecture designed for growth

## 📚 Learn More

- [Creating Custom Agents](docs/creating-agents.md) - Build specialists for your needs  
- [Best Practices](docs/best-practices.md) - Get the most from your AI team

## 💬 Join The Community

- ⭐ **Star this repo** to show support
- 🐛 [Report issues](https://github.com/vijaythecoder/awesome-opencode-agents/issues)
- 💡 [Share ideas](https://github.com/vijaythecoder/awesome-opencode-agents/discussions)
- 🎉 [Success stories](https://github.com/vijaythecoder/awesome-opencode-agents/discussions/categories/show-and-tell)

## 📜 About This Project

This repository is a **fork/pivot** of the original [Awesome Claude Agents](https://github.com/vijaythecoder/awesome-claude-agents) project, now focused primarily on **OpenCode**.

### Changes Made
- **Platform Migration**: Converted from Claude Code to OpenCode as the primary platform
- **Configuration Format**: Migrated `CLAUDE.md` (YAML frontmatter) → `AGENTS.md` (free-form markdown)
- **Documentation**: Updated all documentation with OpenCode-first focus
- **Naming**: Renamed references from "Awesome Claude Agents" to "Awesome OpenCode Agents"
- **Compatibility**: Agent definitions work on both platforms, but project configuration differs

### Compatibility

**Agent definitions** (the 24 YAML files in `agents/`) work on both OpenCode and Claude Code!

- ✅ Agent invocation: Works on both platforms
- ✅ Task execution: Works on both platforms
- ✅ All 24 agents: Fully functional on both platforms

**Configuration note**: This repo uses `AGENTS.md` (OpenCode format) instead of `CLAUDE.md`, but the agents themselves work perfectly on Claude Code.

**Original Repository**: [vijaythecoder/awesome-claude-agents](https://github.com/vijaythecoder/awesome-claude-agents)

## 📄 License

MIT License - Use freely in your projects!

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=vijaythecoder/awesome-opencode-agents&type=Date)](https://www.star-history.com/#vijaythecoder/awesome-opencode-agents&Date)
---

<p align="center">
  <strong>Transform your AI coding experience into a development team that ships production-ready features</strong><br>
  <em>Simple setup. Powerful results. Just describe and build.</em>
</p>

<p align="center">
  <a href="https://github.com/vijaythecoder/awesome-opencode-agents">GitHub</a> •
  <a href="docs/creating-agents.md">Documentation</a> •
  <a href="https://github.com/vijaythecoder/awesome-opencode-agents/discussions">Community</a>
</p>
