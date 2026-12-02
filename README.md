# ♻️ G.R.U — Gerenciador de Resíduos Urbanos

**Projeto Integrador · ADS · FATEC Carapicuíba**

O G.R.U monitora **lixeiras inteligentes** e organiza a coleta de resíduos. Instituições cadastram suas lixeiras, acompanham o nível de ocupação em tempo real e distribuem as coletas entre os coletores. O Dashboard do administrador traz o **Ciclo**, um assistente com IA que gera insights e prevê quando cada lixeira vai encher.

🌐 **Site:** https://messiasbalieiro.github.io/G.R.U/

---

## ✨ Funcionalidades

**Administrador**
- Dashboard com KPIs, ocupação por lixeira, tipos de resíduo e ranking de coletores
- Cadastro e remoção de lixeiras e coletores da instituição
- Exportação de relatórios em PDF
- 🤖 **Ciclo**: chatbot com IA que responde com base nos dados dos gráficos

**Coletor**
- Lista de lixeiras e instituições vinculadas
- Registro de coletas e histórico

**Geral**
- Login por e-mail e senha ou login social (Google, Microsoft e Apple, via Firebase)
- Consulta de endereço por CEP

---

## 🧱 Arquitetura

```
┌──────────────────────┐      ┌──────────────────────┐
│  Site (Flutter Web)  │      │ App Android (Flutter)│
│   frontend/gru       │      │   frontend/gru_app   │
└──────────┬───────────┘      └──────────┬───────────┘
           │          HTTP / JSON         │
           └──────────────┬───────────────┘
                          ▼
              ┌───────────────────────┐
              │  Backend Node.js      │
              │  Express + Mongoose   │──► MongoDB Atlas
              │  backend/             │
              │   └─ Ciclo (RAG +     │──► API Gemini
              │      agente com IA)   │
              └───────────────────────┘
```

---

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| **Site** | Flutter Web, Provider, Firebase Auth, pdf/printing |
| **App Android** | Flutter, Provider, http |
| **Backend** | Node.js, Express 5, Mongoose (MongoDB), JWT (jose), dotenv |
| **Chatbot Ciclo** | Google Gemini 2.5 Flash, RAG com TF-IDF, function calling (ReAct), Gradio |
| **Deploy** | GitHub Actions + GitHub Pages (site) |

---

## 📁 Estrutura

```
G.R.U/
├── backend/            # API Node.js (Express + MongoDB)
│   └── src/
│       ├── routes/       # Rotas: /users, /trashes, /residues, /organizations, /ciclo
│       ├── controllers/
│       ├── services/     # Regras de negócio + Ciclo (RAG e ferramentas)
│       ├── models/       # Schemas Mongoose
│       ├── Middlewares/  # Autenticação e permissões por papel
│       └── data/ciclo-knowledge/  # Base de conhecimento do Ciclo (Markdown)
├── frontend/
│   ├── gru/            # Site (Flutter Web)
│   └── gru_app/        # App Android (Flutter)
├── ciclo/              # Notebook do chatbot (RAG + Gradio)
└── .github/workflows/  # Deploy automático do site
```

---

## 🚀 Como rodar

### Pré-requisitos
- [Node.js](https://nodejs.org/) 18 ou superior
- [Flutter](https://flutter.dev/) (canal stable)
- Um banco MongoDB (por exemplo, [MongoDB Atlas](https://www.mongodb.com/atlas))

### 1. Backend
```bash
cd backend
cp .env.example .env     # preencha as variáveis no .env
npm install
npm run reload           # http://localhost:3000
```

Variáveis principais do `.env`:

| Variável | Descrição |
|---|---|
| `PORT` | Porta da API (padrão `3000`) |
| `DB_CONNECTION` | String de conexão do MongoDB |
| `CICLO_API_KEY` | Chave da API Gemini ([gere aqui](https://aistudio.google.com/apikey)). Sem ela, o Ciclo roda em modo offline |
| `CICLO_PROVIDER` / `CICLO_MODEL` | `gemini` / `gemini-2.5-flash` |
| `CORS_ORIGIN` | Domínio do site (`*` só em desenvolvimento) |
| `FIREBASE_PROJECT_ID` | ID do projeto Firebase, usado no login social |

### 2. Site
```bash
cd frontend/gru
flutter pub get
flutter run -d chrome --dart-define=GRU_API_URL=http://localhost:3000
```

### 3. App Android
```bash
cd frontend/gru_app
flutter pub get
flutter run                                                     # emulador
flutter run --dart-define=GRU_API_URL=http://SEU_IP:3000        # celular físico na mesma rede Wi-Fi
```

---

## 🔌 Principais rotas da API

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/users/login` | Login por e-mail e senha |
| `POST` | `/users/social-login` | Login social (Firebase) |
| `POST` | `/users/create-user` | Cadastro de usuário |
| `GET` | `/trashes/all-trashes` | Lista as lixeiras |
| `POST` | `/trashes/colect-trash` | Registra uma coleta |
| `GET` | `/residues/all-residues` | Lista os resíduos |
| `POST` | `/organizations/add-trash` | Vincula uma lixeira à instituição (admin) |
| `POST` | `/organizations/add-colector` | Vincula um coletor à instituição |
| `POST` | `/ciclo/chat` | Envia uma pergunta ao chatbot Ciclo |

---

## 🤖 Ciclo, o chatbot do Dashboard

O Ciclo combina **RAG** (base de conhecimento em Markdown, buscada com TF-IDF e similaridade de cosseno) com um **agente** que usa 8 ferramentas sobre os dados do Dashboard: resumo, lixeiras prioritárias, previsão de enchimento, composição de resíduos, desempenho dos coletores e outras.

Cada gráfico tem um botão **✨ Perguntar ao Ciclo**. Cada resposta indica quais gráficos foram usados, e esses gráficos ficam destacados na tela.

A chave da API fica **só no servidor**, nunca no app nem no site. Mais detalhes em [`ciclo/README.md`](ciclo/README.md).

---

## 🌱 Objetivos de Desenvolvimento Sustentável

O projeto se relaciona com as ODS **9** (Indústria, inovação e infraestrutura), **11** (Cidades e comunidades sustentáveis), **12** (Consumo e produção responsáveis) e **13** (Ação contra a mudança global do clima).

---

## 👥 Equipe

- **Messias Balieiro**: [@MessiasBalieiro](https://github.com/MessiasBalieiro)
<!-- Adicione aqui os demais integrantes do grupo -->

📧 Contato: gru.equipe.atendimento@gmail.com