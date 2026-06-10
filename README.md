

NeoNews Live Converter

Visão Geral
API responsável pela conversão de URLs do YouTube em links HLS monitorados pelo
NeoNews.

- 🔄 **Rodízio de 3 cookies** – redundância real e tolerância a falhas
- 📧 **Alertas inteligentes** – notificações por e-mail em 4 níveis de severidade (atenção, crítico, emergência, recuperação)
- 📊 **Dashboard em tempo real** – filtros, busca, linha do tempo, gráficos de atividade
- 🛡️ **Validação rigorosa de cookies** – evita falsos positivos
- ⚡ **Alta performance** – utiliza `yt-dlp` para extração e renovação de streams

## 🚀 Funcionalidades

### Gerenciamento de Cookies
- Suporte a **3 cookies individuais** (cookie1.txt, cookie2.txt, cookie3.txt)
- Validação por domínio (`.youtube.com`) e tamanho mínimo (5000 bytes)
- Upload de novos cookies via interface ou API
- Sistema de falhas consecutivas (até 5 tentativas)

### Alertas por E-mail
| Nível | Condição | Cooldown |
|-------|----------|----------|
| 🟡 Atenção | 1 cookie inválido (2 válidos) | 1 hora |
| 🟠 Crítico | 1 cookie restante | 1 hora |
| 🔴 Emergência | 0 cookies válidos | 30 min |
| 🟢 Recuperação parcial | Cookie individual reativado | imediato |
| 🟢 Recuperação total | 3/3 válidos | 1 hora |

### Dashboard
- ✅ Status do servidor e uptime
- ✅ Contagem de lives ativas e totais
- ✅ Tabela de monitores com LIVE ID, status e falhas
- ✅ Busca por LIVE ID e filtros (TODOS/ONLINE/ENCERRADA)
- ✅ Painel de autenticação com visualização resumida dos 3 cookies
- ✅ Barra de falhas consecutivas
- ✅ Linha do tempo de eventos
- ✅ Gráfico de atividade (últimos 60 min)

### Monitoramento de Lives
- 🔄 Renovação automática de streams `.m3u8` via `yt-dlp`
- 🧠 Scheduler integrado para verificação periódica
- 📡 Rota proxy `/neonews/:videoId.m3u8` para distribuição segura

## 📦 Instalação

### Pré-requisitos
- Node.js ≥ 18.0.0
- npm ou yarn
- yt-dlp (executável na raiz ou no PATH)

📁 Estrutura do Projeto

.
├── alerts/              # Módulo de envio de e-mails
│   └── emailAlerts.js   # Lógica de alertas por nível
├── api/                 # Conversão e monitoramento de lives
│   └── convert.js       # Integração com yt-dlp
├── public/              # Front-end (dashboard, conversor, etc.)
│   ├── dashboard.html   # Interface principal
│   ├── converter.html   # Ferramenta de conversão de URLs
│   └── admin/           # Páginas administrativas
├── cookies/             # Armazenamento dos 3 cookies (ignorado pelo git)
├── app.js               # Servidor principal
├── scheduler.js         # Agendador de verificações periódicas
├── systemState.js       # Estado global do sistema (failover, etc.)
├── .env.example         # Exemplo de variáveis de ambiente
└── package.json


Links do Sistema
Descrição URL
Status do Sistema http://localhost:3002/dashboard.html
Conversor de Live Teste http://localhost:3002/converter.html


