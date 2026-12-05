# 📔 Diário de Desenvolvimento — Dia 01

| Campo | Informação |
| --- | --- |
| **Projeto** | Recomendador de Música (projeto de estudo/aprendizagem) |
| **Autor** | Demetrio |
| **Data** | 05/12/2026 |
| **Dia** | 01 |
| **Status geral** | ✅ Primeiro fluxo conversacional funcionando no LangGraph |

---

## 1. 🎯 Objetivo do dia

Fazer a aplicação **conversar de verdade**: ter o fluxo LangGraph executável, com a integração ao OpenRouter implementada e o nó de chat gerando respostas do LLM que pudessem ser testadas no **chat do LangSmith**.

---

## 2. 📌 Ponto de partida

A aplicação já existia como **estrutura/esqueleto**: grafo declarado no `graph.ts`, nós com assinaturas prontas, schemas Zod em `prompts/v1/` e serviço OpenRouter esboçado. Nada disso estava conectado — os nós apenas devolviam o estado sem chamar o modelo.

O dia começou pela parte mais básica e, curiosamente, a mais dolorosa: **estabilizar o ambiente** (`docker-compose.yml` e `package.json`).

---

## 3. 🔧 O que foi feito

### 3.1 Estabilização de dependências e infraestrutura

- **`package.json`** alinhado para Node 24 (`engines: >=24.10.0`) rodando TypeScript via `--experimental-strip-types`, **sem etapa de build/`tsc`**.
- **`better-sqlite3`** (módulo nativo C++) compatibilizado por meio do campo `allowScripts`, que registra **duas versões** (`12.6.2` e `11.10.0`) — reflexo do processo de tentativa e erro para estabilizar o binário.
- **`docker-compose.yml`** com **PostgreSQL 16** (`postgres:16-alpine`), volume nomeado para persistência e **healthcheck** via `pg_isready`, garantindo que o banco só seja considerado pronto quando aceitar conexões.
- **`zod/v3`**: padronizado o import `from 'zod/v3'` no código, convivendo com o `zod@^4.0.0` declarado no `package.json` (subpath de compatibilidade).

### 3.2 Integração OpenRouter (`openrouterService.ts`)

Implementado o serviço real de geração:

- `ChatOpenAI` apontando para `https://openrouter.ai/api/v1`;
- **roteamento multi-modelo** com `models: [...]` e `provider.sort.by: 'throughput'` (escolha automática do provedor com resposta mais rápida);
- método `generateStructured` usando **`createAgent` + `providerStrategy(schema)`** para saída estruturada (Zod);
- contrato de retorno com **`success`/`data`** e **`success`/`error`** (falha tratada sem derrubar o fluxo).

### 3.3 Nó de chat (`chatNode.ts`)

O coração do dia:

- monta o **system prompt** e o **user prompt** a partir dos templates em `prompts/v1/chatResponse.ts`;
- envia o histórico da conversa como contexto;
- chama `generateStructured` com `ChatResponseSchema`;
- em caso de sucesso, devolve `AIMessage` com a resposta e propaga `extractedPreferences` (quando `shouldSavePreferences === true`);
- em caso de falha, responde com uma mensagem amigável de erro.

### 3.4 Nós restantes (deliberadamente adiados)

- `summarizationNode.ts` e `savePreferencesNode.ts` **continuam como stubs** (retornam `{...state}`).
- O roteamento (`routeAfterChat`, `routeAfterSavePreferences`) já está funcional e preparado para o dia em que esses nós forem implementados.

---

## 4. ⚠️ Desafios encontrados

| Desafio | Causa raiz | Impacto |
| --- | --- | --- |
| Binário nativo do `better-sqlite3` quebrando | Dependência C++ sensível à versão do Node | Instabilidade recorrente na instalação |
| Conflito entre `zod` v4 (declarado) e código em v3 | Major de breaking changes | Erros de tipo/import até padronizar `zod/v3` |
| Banco desalinhado com a aplicação | Subida do Postgres sem garantia de prontidão | Conexões que falhavam por timing |
| "Recheio" de outro projeto | `xTitle: 'IA Devs - Prompt Chaining Article Generator'` hardcoded | Rastro de reaproveitamento sem limpeza |

---

## 5. ✅ Soluções aplicadas

- `engines` com Node ≥ 24.10 + `allowScripts` explicitando as versões do `better-sqlite3`.
- Adoção consistente de `zod/v3` em todo o código que depende de schema.
- Healthcheck no Postgres para eliminar a corrida de inicialização.
- Bloco `try/catch` no `generateStructured` com contrato de erro, impedindo que uma falha do LLM quebre a conversa.

---

## 6. 📊 Estado atual da aplicação

| Componente | Status |
| --- | --- |
| Chat de terminal (`src/index.ts`) | ✅ Funcional |
| Grafo LangGraph (`graph.ts`) | ✅ Compila e executa |
| Integração OpenRouter | ✅ Implementada e em uso |
| Nó de chat (`chatNode.ts`) | ✅ Implementado |
| Teste via chat do LangSmith | ✅ Realizado com respostas do LLM |
| Nó de preferências (`savePreferencesNode`) | ⬜ Stub (não implementado) |
| Nó de sumarização (`summarizationNode`) | ⬜ Stub (não implementado) |
| Persistência de memória (checkpointer) | ⬜ Não configurada (`thread_id` ainda não persiste) |

---

## 7. 💡 Aprendizados do dia

1. **Ambiente é fundação** — o dia "começou" nas dependências antes de qualquer lógica de IA. Node nativo + TypeScript sem build + módulo nativo é uma combinação que exige alinhar versões com precisão.
2. **Saída estruturada dá trabalho, mas compensa** — `createAgent` + `providerStrategy` permitiu casar o resultado do LLM com o schema Zod, deixando o `chatNode` simples.
3. **Stub explícito é melhor que gambiarra** — manter `savePreferences` e `summarize` como pass-through foi a escolha certa: o fluxo funciona hoje sem comportamento simulado no caminho de roteamento.
4. **Resíduo precisa ser marcado** — o `xTitle` de outro projeto não quebrou nada, mas merece ficar registrado como dívida (abaixo) para não virar "bug invisível" no futuro.

---

## 8. 🧾 Dívidas técnicas registradas

1. **`config.ts`**: `xTitle` e `httpReferer` hardcoded — mover para o `.env` (variáveis já existem no `.env.example`).
2. **`config.ts`**: `console.assert` **não interrompe a execução** no Node. Substituir por validação que falhe de verdade.
3. **`graph.ts`**: sem **checkpointer** — `thread_id` enviado pelo terminal ainda não persiste histórico entre chamadas.
4. **Tipagem folgada**: `extractedPreferences` e `conversationSummary` como `z.any()` — fechar o schema quando os nós forem implementados.
5. **README desatualizado**: descreve uma implementação anterior (MemorySaver/LibSQL) e contém trechos de outro projeto.

---

## 9. 🚀 Próximos passos (Dia 02)

1. Implementar **`savePreferencesNode`** conectando o `PreferencesService` (SQLite/Knex) ao grafo;
2. Implementar **`summarizationNode`** para ativar a lógica de `needsSummarization`;
3. Configurar o **checkpointer** para persistir histórico entre chamadas;
4. Limpar `config.ts` (resíduo de outro projeto + validação de chave).