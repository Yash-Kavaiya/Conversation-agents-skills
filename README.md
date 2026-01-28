# Conversation Agents Skills

[![Clawdbot](https://img.shields.io/badge/Powered%20by-Clawdbot-blue)](https://clawd.bot)
[![Dialogflow CX](https://img.shields.io/badge/Dialogflow-CX-orange)](https://cloud.google.com/dialogflow/cx/docs)

A collection of specialized Clawdbot skills for managing Google Dialogflow CX conversational agents. These skills provide modular, focused capabilities for different aspects of Dialogflow CX development and management.

## Skills Overview

This repository contains 5 specialized skills, each targeting specific Dialogflow CX functionalities:

### 🔧 dialogflow-cx-agents
**Manage agents, environments, versions, deployments, and changelogs**
- Create, update, and delete Dialogflow CX agents
- Handle environment configurations and deployments
- Track version history and changelogs
- Ideal for agent lifecycle management

### 🧠 dialogflow-cx-nlu
**Handle intents, entity types, session entity types, and examples**
- Manage natural language understanding components
- Create and train intents with training phrases
- Define and update entity types
- Handle example utterances and annotations

### 🌊 dialogflow-cx-flows
**Manage flows, pages, and transition route groups**
- Design conversation flows and page structures
- Configure transition routes and conditions
- Build complex dialog trees
- Optimize conversation paths

### 💬 dialogflow-cx-conversations
**Handle sessions, conversation history, and testing**
- Manage conversation sessions
- Access and analyze conversation history
- Test intents and flows
- Debug conversation flows

### ⚡ dialogflow-cx-advanced
**Advanced features: generators, tools, playbooks, webhooks, security**
- Configure generators and custom tools
- Set up webhooks and integrations
- Manage security settings and policies
- Handle advanced agent configurations

## Prerequisites

- [Clawdbot](https://clawd.bot) installed and configured
- Google Cloud project with Dialogflow CX API enabled
- Service account or OAuth credentials with Dialogflow API access
- `gcloud` CLI authenticated (recommended)

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/Yash-Kavaiya/Conversation-agents-skills.git
   cd Conversation-agents-skills
   ```

2. Copy the skill directories to your Clawdbot skills folder:
   ```bash
   cp -r dialogflow-cx-* /path/to/clawdbot/skills/
   ```

3. Restart Clawdbot to load the new skills

## Authentication

### Option 1: gcloud CLI (Recommended)
```bash
gcloud auth application-default login
```

### Option 2: Service Account
```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
```

## Usage

Each skill provides specific commands and workflows. For example:

- **Create Agent**: Use `dialogflow-cx-agents` skill with agent creation parameters
- **Train Intents**: Use `dialogflow-cx-nlu` skill for intent management
- **Design Flows**: Use `dialogflow-cx-flows` skill for conversation design
- **Test Conversations**: Use `dialogflow-cx-conversations` skill for testing
- **Configure Advanced Features**: Use `dialogflow-cx-advanced` skill for integrations

## API Reference

All skills use the Dialogflow CX v3beta1 API. Key endpoints:

- Agents: `projects/{project}/locations/{location}/agents`
- Flows: `projects/{project}/locations/{location}/agents/{agent}/flows`
- Intents: `projects/{project}/locations/{location}/agents/{agent}/intents`
- Sessions: `projects/{project}/locations/{location}/agents/{agent}/sessions`

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is part of the Clawdbot ecosystem. See individual skill licenses for details.

## Support

- [Clawdbot Documentation](https://docs.clawd.bot)
- [Dialogflow CX Docs](https://cloud.google.com/dialogflow/cx/docs)
- [GitHub Issues](https://github.com/Yash-Kavaiya/Conversation-agents-skills/issues)

## Author

Created by [Yash Kavaiya](https://github.com/Yash-Kavaiya) for enhanced Dialogflow CX development workflows.