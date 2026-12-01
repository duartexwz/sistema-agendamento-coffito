# Arquitetura Técnica — FitLife

Documentação técnica consolidada com base nas tecnologias e características informadas no briefing do projeto.

## 1. Stack tecnológica

| Camada | Tecnologia | Papel no projeto |
|---|---|---|
| **Mobile** | React Native | App iOS e Android com base compartilhada. |
| **Linguagem** | TypeScript | Tipagem estática e segurança no desenvolvimento. |
| **Backend/API** | Node.js | Serviços de negócio, autenticação e orquestração. |
| **Banco de dados** | PostgreSQL | Persistência relacional de usuários, treinos e progresso. |
| **BaaS/Serviços** | Firebase | Serviços complementares (ex.: notificações, auth/analytics, conforme necessidade). |
| **Design** | Figma | Protótipos, UI e handoff de design. |
| **Containerização** | Docker | Padronização de ambiente de desenvolvimento/deploy. |
| **Testes** | Jest | Testes automatizados de unidades/componentes/serviços. |

## 2. Visão de arquitetura

```mermaid
flowchart LR
    U[Usuário iOS/Android] --> APP[App React Native + TypeScript]
    APP --> API[API Node.js]
    API --> DB[(PostgreSQL)]
    API --> FB[Firebase]
    API --> W[Wearables / Health APIs]
    T[Painel Web do Treinador] --> API
```

### Responsabilidades por componente

| Componente | Responsabilidades |
|---|---|
| **App mobile** | Onboarding, painel diário, execução de treinos, conquistas, lembretes, consumo de API. |
| **API Node.js** | Regras de negócio, personalização de treinos, metas, progresso, autenticação/autorização. |
| **PostgreSQL** | Dados de usuários, perfis, planos, sessões de treino, métricas, conquistas. |
| **Firebase** | Suporte a notificações push, eventos/analytics e/ou autenticação, conforme implementação. |
| **Wearables** | Ingestão de métricas (passos, batimentos, atividades) para sincronização. |
| **Painel web do treinador** | Visão administrativa/operacional de acompanhamento (versão web de apoio). |

## 3. Domínios funcionais

| Domínio | Entidades/Conceitos | Funcionalidades |
|---|---|---|
| **Identidade e perfil** | Usuário, objetivo, nível, disponibilidade | Onboarding em 3 passos, perfil fitness. |
| **Treinos** | Plano, treino, exercício, sessão | Treinos personalizados por IA, execução e histórico. |
| **Progresso** | Meta diária, sequência, métricas | Painel diário, acompanhamento em tempo real. |
| **Engajamento** | Conquista, badge, lembrete | Gamificação, notificações inteligentes. |
| **Integrações** | Wearable, atividade externa | Sincronização com wearables. |

## 4. Modelagem de dados (alto nível)

> Modelo conceitual sugerido para suportar as funcionalidades descritas.

| Tabela | Campos principais (sugestão) | Observações |
|---|---|---|
| `users` | `id`, `name`, `email`, `created_at` | Conta do usuário. |
| `fitness_profiles` | `user_id`, `goal`, `level`, `weekly_availability` | Base do onboarding. |
| `workout_plans` | `id`, `user_id`, `source`, `active` | Plano personalizado (inclui IA). |
| `workout_sessions` | `id`, `plan_id`, `scheduled_for`, `status` | Sessões diárias/planejadas. |
| `workout_exercises` | `id`, `session_id`, `name`, `sets`, `reps`, `load` | Execução do treino. |
| `progress_entries` | `id`, `user_id`, `date`, `metric`, `value` | Métricas e progresso. |
| `streaks` | `user_id`, `current_days`, `best_days` | Sequência de dias. |
| `achievements` | `id`, `user_id`, `type`, `unlocked_at` | Conquistas/gamificação. |
| `reminders` | `id`, `user_id`, `schedule`, `channel`, `enabled` | Lembretes inteligentes. |
| `wearable_connections` | `id`, `user_id`, `provider`, `status`, `last_sync_at` | Sincronização com wearables. |

## 5. API e integrações (contratos sugeridos)

| Área | Endpoint/Integração (exemplo) | Finalidade |
|---|---|---|
| **Auth** | `POST /auth/login`, `POST /auth/register` | Autenticação de usuários. |
| **Onboarding** | `POST /profile/onboarding` | Salvar objetivo, nível e disponibilidade. |
| **Plano** | `GET /workouts/plan`, `POST /workouts/generate` | Obter/gerar plano personalizado por IA. |
| **Progresso** | `GET /progress/daily`, `POST /progress/entries` | Painel diário e métricas. |
| **Gamificação** | `GET /achievements`, `GET /streaks` | Conquistas e sequência. |
| **Lembretes** | `PUT /reminders/preferences` | Configurar lembretes inteligentes. |
| **Wearables** | `POST /integrations/wearables/connect` | Sincronização com dispositivos. |

## 6. Requisitos não funcionais

| Requisito | Diretriz | Evidência/Meta |
|---|---|---|
| **Performance** | Otimizar carregamento e respostas da API. | Tempo de carregamento **-35%**. |
| **Engajamento** | UX guiada, gamificação e lembretes. | Retenção em 30 dias **+45%**. |
| **Qualidade percebida** | Fluxos claros e estáveis em mobile. | Nota média **4,8** nas lojas. |
| **Disponibilidade** | App publicado e operacional. | Status **Em produção**. |
| **Segurança** | Proteger dados pessoais e de saúde; autenticação segura. | Aplicar boas práticas (HTTPS, secrets, least privilege). |
| **Observabilidade** | Monitorar erros, performance e funil de retenção. | Logs, métricas e alertas. |

## 7. Execução local (referência)

> Como o briefing não inclui comandos exatos do repositório FitLife, esta seção descreve um fluxo padrão compatível com a stack informada. Ajustar conforme `package.json`, `docker-compose` e scripts reais do repo.

### Pré-requisitos

- Node.js LTS
- Docker e Docker Compose
- PostgreSQL (local ou via Docker)
- Ambiente mobile React Native (Android Studio/Xcode, conforme plataforma)

### Variáveis de ambiente (sugestão)

```env
# API
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/fitlife

# Firebase (exemplo)
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

# App
API_BASE_URL=http://localhost:3000
```

### Comandos típicos

```bash
# instalar dependências
npm install

# subir serviços auxiliares
docker compose up -d

# rodar API
npm run dev:api

# rodar app mobile
npm run android
npm run ios

# testes
npm test
```

## 8. Testes e qualidade

| Tipo | Ferramenta | Cobertura esperada |
|---|---|---|
| **Unitários** | Jest | Regras de negócio, utilitários, componentes. |
| **Integração** | Jest/supertest (sugestão) | Endpoints da API e persistência. |
| **E2E mobile** | Detox/Appium (sugestão) | Onboarding, treino diário, conquistas. |
| **Usabilidade** | Testes com usuários | Validação de fluxos e clareza da UI. |

## 9. Deploy e operação

| Item | Diretriz |
|---|---|
| **Plataformas** | Publicação iOS e Android. |
| **Web** | Painel do treinador como versão web de apoio. |
| **CI/CD** | Pipeline com lint, testes, build e publicação (sugestão). |
| **Containers** | Docker para padronizar ambientes. |
| **Monitoramento** | Acompanhar crashes, latência, retenção e conversão de onboarding. |

## 10. Riscos e próximos passos

| Risco | Mitigação |
|---|---|
| Personalização por IA inadequada ao nível do usuário | Revisão humana, limites de progressão, feedback do usuário. |
| Baixa adesão a notificações | Lembretes inteligentes com frequência configurável e opt-out. |
| Integração com wearables heterogênea | Camada de adaptadores por fornecedor e sincronização resiliente. |
| Dados sensíveis de saúde | Minimização de dados, criptografia, políticas de acesso e consentimento. |
