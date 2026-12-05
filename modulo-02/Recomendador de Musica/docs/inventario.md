# Inventário da aplicação

## Visão geral

O projeto é um protótipo de recomendador musical conversacional, implementado em TypeScript para Node.js. A interface atualmente disponível é um chat de terminal. A arquitetura prevê um fluxo com LangGraph, respostas geradas por um modelo via OpenRouter e armazenamento de preferências; porém, partes importantes desse fluxo ainda são apenas estruturas ou stubs. No estado atual, a aplicação não gera respostas com IA nem persiste preferências.

## Composição

| Área | Arquivos | Responsabilidade atual |
| --- | --- | --- |
| Entrada de terminal | `src/index.ts` | Lê `--user`, cria um identificador de sessão, inicia uma conversa e encaminha mensagens digitadas para o grafo. |
| Configuração | `src/config.ts`, `.env.example` | Define modelo, parâmetros do cliente OpenRouter e uma URI de banco PostgreSQL. Exige `OPENROUTER_API_KEY`. |
| Grafo | `src/graph/graph.ts`, `src/graph/factory.ts` | Declara o estado da conversa, cria o grafo e fornece uma função para instanciá-lo. |
| Nós e roteamento | `src/graph/nodes/` | Define os nós de chat, sumarização e salvamento de preferências, além das condições de roteamento. Os três nós atualmente retornam o estado sem processá-lo. |
| Integração com LLM | `src/services/openrouterService.ts` | Configura um cliente compatível com OpenAI apontado para a API do OpenRouter e expõe geração estruturada. Não é chamado pelos nós atuais. |
| Preferências | `src/services/preferencesService.ts` | Implementa operações de leitura e gravação de preferências com Knex e SQLite (`better-sqlite3`). Não é conectado ao grafo ou à entrada de terminal. |
| Prompts e schemas | `src/prompts/v1/` | Define schemas Zod e instruções para resposta conversacional, extração de preferências e sumarização. Não são usados pelos nós atuais. |
| Execução e testes | `package.json`, `langgraph.json`, `tests/chat.e2e.test.ts` | Scripts para chat, testes e servidor LangGraph; o teste descreve comportamentos esperados de conversa e memória. |
| Infraestrutura de banco | `docker-compose.yml` | Define um serviço PostgreSQL local para desenvolvimento. O serviço não é utilizado pelo fluxo atual. |

## Integrações e configuração

### LangGraph

O grafo compilado em `src/graph/graph.ts` tem estado para mensagens, contexto do usuário, preferências extraídas, resumo e sinalizadores de sumarização. A sessão de terminal envia `thread_id` na configuração, mas o grafo não configura um checkpointer. Portanto, esse identificador, por si só, não persiste histórico entre chamadas.

As dependências de checkpointer PostgreSQL e SQLite estão declaradas no projeto, mas não são instanciadas na construção atual do grafo.

### OpenRouter

`src/services/openrouterService.ts` configura `ChatOpenAI` com a URL base `https://openrouter.ai/api/v1`, chave de API, cabeçalhos e modelo definido em `src/config.ts` (`upstage/solar-pro-3:free`). A configuração atual usa `OPENROUTER_API_KEY`; o referenciador HTTP está vazio e o título está definido no código, em vez de serem lidos das variáveis de mesmo propósito presentes no `.env.example`.

O serviço oferece geração com resposta estruturada, mas nenhum nó chama esse método. Assim, a integração está preparada no código, porém não participa das conversas executadas no momento.

### Armazenamento de preferências e PostgreSQL

Há duas abordagens distintas no repositório, sem integração entre si:

- `PreferencesService` cria a tabela `user_preferences` em SQLite e implementa mesclagem, leitura e atualização de preferências e resumos.
- `docker-compose.yml` disponibiliza PostgreSQL, e `src/config.ts` contém uma URI PostgreSQL em `config.memory.dbUri`.

O serviço SQLite não é instanciado pelo grafo nem pelo CLI. A URI PostgreSQL não é usada pelo `buildGraph()`. Em seu lugar, `src/graph/factory.ts` expõe um armazenamento substituto cuja busca sempre retorna uma lista vazia; não há operação de gravação nesse armazenamento.

### LangSmith e outras dependências

`.env.example` inclui variáveis de tracing do LangSmith/LangChain. Não há inicialização explícita do LangSmith no código da aplicação. Também existem dependências de LibSQL e Hugging Face no `package.json`, mas elas não aparecem no fluxo implementado descrito acima.

## Fluxo atual

```text
Usuário no terminal
  └─ src/index.ts
      ├─ buildGraph()
      ├─ tenta buscar memórias no armazenamento substituto (sempre vazio)
      ├─ envia a mensagem inicial ao grafo
      └─ para cada mensagem digitada:
          └─ graph.invoke(...)
              └─ START → chat → roteamento condicional
                  ├─ extractedPreferences presente → savePreferences → END
                  ├─ needsSummarization presente → summarize → END
                  └─ nenhum sinalizador presente → END
```

Na prática, os nós `chat`, `savePreferences` e `summarize` apenas devolvem o estado sem chamar o modelo nem gravar dados. Como a entrada inicial não define preferências extraídas nem solicita sumarização, o caminho normal termina logo após o nó `chat`. Consequentemente, o terminal não recebe uma resposta de IA: o estado não contém uma nova mensagem de assistente para exibir.

O identificador de usuário passado com `--user` é transformado em `user-<id>` e usado como identificador de thread e usuário. Sem `--user`, é criado um identificador baseado no horário. O código também tenta carregar contexto salvo no início, mas a busca atual sempre retorna vazio.

## Estado funcional e lacunas

- **Disponível:** interface interativa de terminal, compilação do grafo e estrutura de roteamento.
- **Configurado, mas não conectado ao fluxo:** cliente OpenRouter, schemas/prompts, serviço SQLite de preferências, serviço PostgreSQL do Compose e dependências de checkpointer.
- **Ainda não funcional:** geração de resposta, extração e gravação de preferências, sumarização e recuperação de memória entre chamadas.
- **Testes:** `tests/chat.e2e.test.ts` expressa expectativas para resposta de IA, gravação e recuperação de memória e histórico. Essas expectativas não correspondem à implementação atual dos nós e do armazenamento substituto.
- **Documentação existente:** o `README.md` descreve uma implementação anterior com `MemorySaver`/LibSQL e contém trechos de outro projeto; não deve ser tomado como descrição fiel do código atual.
