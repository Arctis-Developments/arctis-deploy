# Arctis Deploy

Deploy contínuo via Git. Build, container, domínio e monitoramento 
gerenciados automaticamente.

https://launch.arctisdev.com

---

## Funcionalidades

- Deploy automático no push
- Detecção automática de framework — Next.js, React, Vue, Angular,
  Node, Python, Go, PHP, Rust, .NET
- Docker isolado por projeto
- Pool de CPU/RAM distribuível livremente entre projetos
- Logs em tempo real via WebSocket
- Domínios customizados com SSL (Cloudflare)
- Auto-sleep em containers inativos
- Pagamentos via Stripe e MercadoPago

---

## Pipeline
clone → analyze → build → deploy → health check

Timeout de build: 15 min. Rollback automático em caso de falha.

---

## Arquitetura
Frontend (Next.js)
└── Backend (Go/Fiber)
├── Deploy-Agent   → Docker

Cada servidor roda um agente próprio. O backend coordena via HTTP.

---

## Stack

- **Frontend:** Next.js 15, TypeScript, Tailwind CSS  
- **Backend:** Go + Fiber, MySQL, Redis  
- **Infra:** Docker, Nginx, Cloudflare

---

## Planos

| Plano   | Preço/mês  | Projetos | RAM  | Disco |
|---------|------------|----------|------|-------|
| Free    | Grátis     | 4        | 2 GB | 12 GB |
| Starter | R$ 29,90   | 4        | 2 GB | 14 GB |
| Pro     | R$ 59,90   | 8        | 4 GB | 42 GB |
| Dev+    | R$ 79,90   | 16       | 8 GB | 80 GB |

---

## Contato

**Discord**: hey._almeida
**E-mail**: contato.arctisdev@gmail.com
