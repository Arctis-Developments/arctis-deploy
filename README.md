# Arctis Deploy  
**Plataforma de deploy automático para quem quer ir para produção sem perder tempo com infraestrutura.**

Arctis Deploy é um SaaS brasileiro de deploy e gerenciamento de aplicações web.  
Ele elimina a camada operacional que normalmente separa código de produção: servidores, Docker, proxy reverso, SSL, monitoramento e limites de recurso.

O foco é simples e inegociável:  
**pegar um repositório Git e colocá-lo no ar, rápido, previsível e com controle.**

Sem scripts frágeis.  
Sem SSH.  
Sem DevOps virar um segundo emprego.

---

## O que o Arctis Deploy resolve

Deploy moderno ainda é burocrático.  
Mesmo com Docker, CI/CD e cloud “simples”, o desenvolvedor acaba gastando tempo demais configurando, corrigindo e mantendo.

O Arctis Deploy atua como uma **camada de abstração completa sobre infraestrutura**, automatizando:

- Deploy automático por commits
- Build otimizado com Docker  
- Provisionamento e isolamento de recursos  
- Exposição segura via domínio e SSL  
- Monitoramento contínuo  
- Controle de custos e limites por plano  

Você escreve código.  
Nós cuidamos do resto.

---

## Como funciona

O sistema é baseado em uma **arquitetura distribuída por agentes**.

Cada servidor de deploy executa um agente próprio, que:
- recebe comandos via API
- gerencia containers Docker
- aplica configurações de proxy e domínio
- reporta métricas e estado em tempo real

O backend coordena tudo.  
O frontend apenas orquestra decisões.

---

## Deploy automático (V2)

O deploy é totalmente automatizado e orientado a detecção.

O sistema identifica frameworks como:
Next.js, React, Vue, Angular, Node.js, Python (Flask/Django), Go, Rust, PHP e .NET.

A partir disso:
- Dockerfiles gerados dinamicamente
- Builds com multi-stage
- Cache de dependências otimizado
- Containers não-root

Logs em tempo real, health checks reais e rollback.

**Resultados práticos:**
- ~95% de sucesso em deploy  
- 2-3 minutos de tempo médio  
- Imagens até 70% menores  

---

## Domínios e SSL

- Subdomínios automáticos da plataforma  
- SSL automático via Cloudflare  
- Domínios próprios com proxy Nginx dedicado  
- Sem downtime

---

## Monitoramento e custos

- CPU, RAM e disco monitorados em tempo real  
- Limites por plano  
- Alertas antes de incidentes  

Projetos gratuitos entram em **auto-sleep** após inatividade, reduzindo custos sem perder estado.

---

## Assinaturas

- Stripe  
- Mercado Pago  

Checkout, webhook e ativação totalmente automatizados.  
Gerenciamento completo pelo dashboard.

---

## Multi-tenancy e times

- Isolamento completo por organização  
- Workspaces por projeto  
- Múltiplos membros  
- Sessões auditáveis

---

## Segurança

- JWT  
- Dados criptografados  
- Containers não-root  
- Headers de segurança  
- Logs de auditoria

---

## Stack

- Frontend: Next.js 14, TypeScript, Tailwind CSS  
- Backend: Go + Fiber  
- Banco: MariaDB/MySQL  
- Cache/filas: Redis  
- Infra: Docker, Nginx, Cloudflare e Servidores Linux

---

## Filosofia

Deploy não deveria ser um ritual obscuro.

Automação onde faz sentido.
Controle onde é necessário.

---

**Arctis Deploy**  
*Infraestrutura não deveria ser o gargalo do seu produto.*
