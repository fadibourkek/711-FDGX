# 🛡️ Guardian SaaS - Discord Server Management Platform

A comprehensive multi-tenant SaaS platform for advanced Discord server management, moderation, automation, and analytics.

## ✨ Features

🔒 **Multi-Tenant Architecture** - Support unlimited Discord servers  
🤖 **Advanced Moderation Engine** - Warnings, jail system, auto-punishments  
⚙️ **Custom Rules Engine** - IF/THEN rules with drag-and-drop builder  
📊 **Analytics Dashboard** - Real-time server insights and metrics  
🎫 **Ticket System** - Support, appeals, and reports management  
🎵 **Music Module** - YouTube integration with queue management  
🧠 **AI Module** - Smart moderation and server insights (Premium)  
🔐 **Role-Based Access** - Owner, Admin, Moderator roles  
💳 **Subscription System** - Free, Pro, Enterprise plans  
📡 **Real-Time Updates** - WebSocket support for live dashboard  
🐳 **Docker Deployment** - Complete containerized setup  

## 📁 Project Structure

```
guardian-saas/
├── backend/                    # NestJS API Server
│   ├── src/
│   │   ├── auth/              # Authentication module
│   │   ├── servers/           # Server management
│   │   ├── moderation/        # Moderation engine
│   │   ├── rules/             # Custom rules engine
│   │   ├── tickets/           # Ticket system
│   │   ├── analytics/         # Analytics engine
│   │   ├── subscriptions/     # Subscription management
│   │   ├── webhooks/          # Discord webhooks
│   │   ├── common/            # Shared utilities
│   │   └── main.ts            # Entry point
│   ├── Dockerfile
│   ├── package.json
│   └── tsconfig.json
├── bot/                        # Discord.js Bot Service
│   ├── src/
│   │   ├── commands/          # Bot commands
│   │   ├── events/            # Discord events
│   │   ├── services/          # Business logic
│   │   ├── utils/             # Utilities
│   │   └── index.ts           # Entry point
│   ├── Dockerfile
│   ├── package.json
│   └── tsconfig.json
├── frontend/                   # Next.js Dashboard
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── utils/
│   ├── public/
│   ├── Dockerfile
│   ├── package.json
│   └── tsconfig.json
├── database/                   # Database
│   └── schema.sql
├── docker-compose.yml
├── .env.example
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Node.js 18+
- Discord Bot Token

### Setup

```bash
# 1. Clone and setup
git clone https://github.com/yourusername/guardian-saas.git
cd guardian-saas

# 2. Configure environment
cp .env.example .env
# Edit .env with your Discord credentials

# 3. Start services
docker-compose up -d

# 4. Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:3001/api
# Bot Service: http://localhost:3002
```

## 🔧 Development

### Backend (NestJS)
```bash
cd backend
npm install
npm run dev
```

### Bot Service (Discord.js)
```bash
cd bot
npm install
npm run dev
```

### Frontend (Next.js)
```bash
cd frontend
npm install
npm run dev
```

## 💳 Subscription Plans

| Plan | Features |
|------|----------|
| **Free** | Basic moderation, 5 rules, 10 tickets/month |
| **Pro** | Advanced moderation, 50 rules, 100 tickets/month, AI |
| **Enterprise** | Unlimited, custom integration, priority support |

## 📚 Documentation

- [Backend Setup](./backend/README.md)
- [Bot Service](./bot/README.md)
- [Frontend Setup](./frontend/README.md)
- [Database Schema](./database/README.md)
- [API Documentation](./backend/API.md)

## 🏗️ Architecture

- **Backend**: NestJS with modular architecture
- **Bot**: Discord.js v14 with event-driven design
- **Frontend**: Next.js 13+ with TypeScript
- **Database**: PostgreSQL with multi-tenant schema
- **Cache**: Redis for sessions and caching
- **Queue**: Bull for async tasks

## 🔒 Security

- JWT-based authentication
- Rate limiting on all endpoints
- CSRF protection
- XSS prevention
- SQL injection prevention
- Encrypted sensitive data
- Audit logs for all actions

## 📝 License

MIT License

## 🤝 Support

- 📧 Email: support@guardian-saas.com
- 🐛 Issues: GitHub Issues

---

**Guardian SaaS** - Protect Your Community 🛡️
