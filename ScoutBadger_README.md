# 🦡 ScoutBadger

> AI-powered platform for gamifying and automating scouting achievement tracking across countries and organizations.

---

## 📌 Overview

ScoutBadger is an intelligent system designed to help scouts, troop leaders, and youth organizations **track badge progress, gamify achievements, and automate administrative tasks** — all powered by AI agents.

Whether you're managing a single troop or coordinating across multiple countries, ScoutBadger brings structure, motivation, and automation to the scouting experience.

---

## 🎯 Key Features

- **🏅 Badge & Achievement Tracking** — Automatically track badge requirements, progress, and completion for individual scouts
- **🎮 Gamification Engine** — Points, leaderboards, streaks, and milestone rewards to keep scouts motivated
- **🤖 AI Agent Automation** — Intelligent agents handle repetitive tasks like progress reminders, report generation, and event scheduling
- **🌍 Multi-Country Support** — Configurable badge systems to match different national scouting organizations (WOSM, WAGGGS, etc.)
- **📊 Leader Dashboard** — Real-time overview of troop progress, upcoming badge expirations, and activity summaries
- **📱 Scout Interface** — Simple interface for scouts to log activities, submit evidence, and check their progress
- **🔔 Smart Notifications** — Automated reminders for upcoming deadlines, badge milestones, and events
- **📁 Evidence Management** — Upload photos, documents, and activity logs as proof of badge completion

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python (FastAPI / Node.js) |
| **AI Orchestration** | OpenClaw / ZeroClaw multi-agent framework |
| **LLM API** | OpenRouter (Claude, Gemini, Qwen) |
| **Frontend** | JavaScript / HTML / CSS |
| **Database** | PostgreSQL / SQLite |
| **Automation** | N8N workflows |
| **Deployment** | Linux (Debian/Ubuntu), Docker |

---

## 🤖 AI Agents

ScoutBadger uses a multi-agent architecture where specialized AI agents handle distinct responsibilities:

- **Tracker Agent** — Monitors badge progress and flags incomplete requirements
- **Motivator Agent** — Sends personalized encouragement and gamification updates to scouts
- **Reporter Agent** — Generates weekly/monthly summaries for troop leaders
- **Scheduler Agent** — Suggests optimal times for badge activities based on troop calendar

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+ or Node.js 18+
- Git
- Linux (recommended) or Windows 10/11

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/scoutbadger.git
cd scoutbadger

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env with your API keys (OpenRouter, etc.)

# Run the application
python main.py
```

### Configuration

Edit `.env` to set up your environment:

```env
OPENROUTER_API_KEY=your_key_here
DATABASE_URL=sqlite:///scoutbadger.db
APP_ENV=development
```

---

## 📁 Project Structure

```
scoutbadger/
├── agents/             # AI agent definitions and logic
│   ├── tracker.py
│   ├── motivator.py
│   ├── reporter.py
│   └── scheduler.py
├── api/                # REST API endpoints
├── core/               # Core badge tracking logic
├── dashboard/          # Leader dashboard (web frontend)
├── db/                 # Database models and migrations
├── workflows/          # N8N automation workflows
├── config/             # Configuration files
├── tests/              # Unit and integration tests
├── .env.example        # Example environment configuration
├── requirements.txt
└── README.md
```

---

## 🌍 Multi-Country Badge Systems

ScoutBadger supports configurable badge frameworks for different national organizations:

- 🇸🇰 Slovenský skauting (Zbor skautov Slovenska)
- 🇨🇿 Junák – český skaut
- 🇬🇧 The Scout Association (UK)
- 🌐 Custom YAML-based badge definitions for any organization

Add your own badge system by creating a config file in `config/badges/`:

```yaml
# config/badges/custom_org.yaml
organization: "My Scout Org"
badge_categories:
  - name: "Outdoor Skills"
    badges:
      - id: "camping_basic"
        name: "Basic Camping"
        requirements:
          - "Complete 2 overnight camping trips"
          - "Set up and pack down a tent independently"
```

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add: your feature description'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for code style guidelines and contribution workflow.

---

## 📋 Roadmap

- [ ] Core badge tracking engine
- [ ] AI agent framework integration
- [ ] Web dashboard for leaders
- [ ] Scout mobile-friendly interface
- [ ] Multi-country badge configuration system
- [ ] Gamification engine (points, leaderboards)
- [ ] Export reports (PDF, CSV)
- [ ] REST API documentation
- [ ] Docker deployment support

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 📬 Contact

Built by a scout and developer who believes technology can make scouting even better.  
Have ideas or want to collaborate? Open an issue or reach out via GitHub Discussions.

---

> *"Be prepared."* — Baden-Powell
