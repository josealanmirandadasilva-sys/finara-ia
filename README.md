# 💰 Finara IA

**Finara** é um agente de IA para gestão financeira de projetos, construído no **Microsoft Copilot Studio** com **Power Automate**, **AI Builder** e **Power BI**.

Ela responde, em linguagem natural, dúvidas sobre orçamento, realizado, desvios, CAPEX, OPEX, centros de custo e projetos, consultando diretamente o modelo de dados de orçamento da empresa no Power BI.

> Exemplo: *"Qual é o orçamento total do PROJETO ALFA em 2026, quanto já foi realizado e quais os desvios?"*
> A Finara gera uma consulta DAX, busca os dados no Power BI e devolve uma análise com os valores mês a mês, a variação em R$ e % e o aviso de até qual mês o realizado está confirmado.

---

## ✨ Funcionalidades

- **Perguntas em linguagem natural** sobre orçamento × realizado, desvios, CAPEX/OPEX, natureza de despesa, centro de custo, empresa e projeto.
- **Texto para DAX**: um prompt de IA traduz a pergunta numa consulta DAX executada no dataset do Power BI.
- **Respostas analíticas**: título, contexto, dados mês a mês, total e comentário sobre os desvios, com valores em R$.
- **Realizado confirmado × previsão**: a resposta deixa claro até que mês o realizado está fechado e o que é forecast.
- **Memória de conversa**: as perguntas seguintes usam um resumo do histórico, o que permite fazer perguntas de acompanhamento.
- **Feedback do usuário**: os botões ✅ / ❌ em cada resposta registram a avaliação numa planilha do Excel no SharePoint.
- **Reset**: o usuário digita "menu", "voltar" ou "recomeçar" e a conversa volta ao início.

---

## 🏗️ Arquitetura

```mermaid
flowchart TD
    U[Usuário] --> I[Tópico Inicial<br/>menu de opções]
    I -->|Dúvidas sobre o Orçamento| O[Tópico Orçamento]
    O -->|1ª pergunta| F1[Fluxo: Extração de Dados]
    O -->|perguntas seguintes| F2[Fluxo: Extração de Dados com Contexto]

    F1 --> P1[AI Builder<br/>Gerador DAX]
    P1 --> BI1[(Power BI<br/>dataset de orçamento)]
    BI1 --> R1[AI Builder<br/>Resposta sem contexto]

    F2 --> P2[AI Builder<br/>Gerador DAX]
    P2 --> C[AI Builder<br/>Compressor de contexto]
    C --> BI2[(Power BI<br/>dataset de orçamento)]
    BI2 --> R2[AI Builder<br/>Resposta com contexto]

    R1 --> O
    R2 --> O
    O -->|botões ✅ / ❌| FB[Tópico Feedback]
    FB --> F3[Fluxo: Coleta de Feedback]
    F3 --> X[(Excel no SharePoint)]
    O -->|menu / voltar| RS[Tópico Reset] --> I
```

---

## 📁 Estrutura do repositório

```
finara-ia/
├── copilot-studio/
│   ├── instrucoes-agente.md        # instruções gerais do agente
│   └── topics/
│       ├── inicial.yaml            # saudação e menu inicial
│       ├── orcamento.yaml          # perguntas sobre orçamento (chama os fluxos)
│       ├── feedback.yaml           # registra ✅ / ❌ das respostas
│       └── reset.yaml              # limpa variáveis e volta ao menu
├── power-automate/
│   └── flows/
│       ├── extracao-dados.json             # 1ª pergunta
│       ├── extracao-dados-contexto.json    # perguntas com histórico
│       └── coleta-feedback.json            # grava feedback no Excel
└── prompts/                        # prompts do AI Builder usados nos fluxos
    ├── gerador-dax.md
    ├── compressor-contexto.md
    ├── resposta-sem-contexto.md
    └── resposta-com-contexto.md
```

---

## 🧩 Componentes

### Tópicos (Copilot Studio)

| Tópico | Gatilho | O que faz |
|---|---|---|
| **Inicial** | Início da conversa (`VarTopico` vazio ou `"Menu"`) | Saúda o usuário e oferece "Dúvidas sobre o Orçamento" ou "Dúvidas sobre Processos" |
| **Orçamento** | `VarTopico = "Orcamento"` | Recebe a pergunta, chama o fluxo certo (com ou sem contexto), mostra a resposta com os botões de avaliação e acumula o histórico em `VarContexto` |
| **Feedback** | Clique em ✅ / ❌ (`MessageEvent = "AnswerFeedback"`) | Envia pergunta, resposta e avaliação ao fluxo de feedback e agradece |
| **Reset** | "resetar", "voltar", "menu", "início", "recomeçar"… | Limpa as variáveis globais e volta ao tópico Inicial |

**Variáveis globais:** `VarTopico`, `VarContexto`, `VarPerguntaUsuario`, `VarResettando`, `VarUltimaAtividade`.

### Fluxos (Power Automate)

| Fluxo | Entradas | Saída | Etapas |
|---|---|---|---|
| **Extração de Dados** | `text` (pergunta) | `resposta` | Gerador DAX → consulta no Power BI → mês atual/anterior → resposta |
| **Extração de Dados com Contexto** | `text` (pergunta), `text_1` (histórico) | `resposta` | Gerador DAX → compressor de contexto → consulta no Power BI → mês atual/anterior → resposta |
| **Coleta de Feedback** | `text` (pergunta), `text_1` (resposta), `text_2` (like) | — | Adiciona uma linha na tabela do Excel |

### Prompts (AI Builder)

| Prompt | Entradas | Função |
|---|---|---|
| `gerador-dax` | `{Pergunta}` | Traduz a pergunta numa consulta DAX (`SUMMARIZE` + `FILTER`) sobre a tabela fato |
| `compressor-contexto` | `{Contexto}` | Resume o histórico num briefing denso por projeto |
| `resposta-sem-contexto` | `{Pergunta}`, `{Tabela JSON}`, `{Mês Atual}`, `{Mês Anterior}` | Escreve a resposta final formatada |
| `resposta-com-contexto` | as mesmas + `{Contexto}` | Escreve a resposta considerando o histórico |

> Os textos entre `{chaves}` são as entradas dinâmicas configuradas no AI Builder.

---

## 📊 Modelo de dados

Tabela fato: **`'Orçamento Detalhado Consolidado'`**

| Coluna | Descrição | Exemplo |
|---|---|---|
| `[Ano]` | Ano (texto) | `"2026"` |
| `[Periodo]` | Mês em caixa alta | `"JANEIRO"` |
| `[Tipo de Orcamento]` | Orçado ou realizado | `"ORÇAMENTO"`, `"REALIZADO"` |
| `[Empresa]` | Empresa | — |
| `[Projeto]` | Projeto | `"PROJETO ALFA"` |
| `[Natureza]` | Categoria de despesa | — |
| `[Descrição]` | Detalhamento do item | — |
| `[Classificação]` | Classificação contábil | `"CAPEX"`, `"OPEX"` |
| `[CC]` | Centro de custo | — |
| `[Valor]` | Valor (métrica somada) | — |

---

## 🚀 Como implantar

1. **Power BI**: publique um dataset com a tabela `Orçamento Detalhado Consolidado` no formato acima.
2. **AI Builder**: crie os quatro prompts da pasta `prompts/`, configurando as entradas dinâmicas indicadas.
3. **Power Automate**: importe os três fluxos e substitua os marcadores pelos valores do seu ambiente:

   | Marcador | Onde encontrar |
   |---|---|
   | `<ID_WORKSPACE_POWERBI>` / `<ID_DATASET_POWERBI>` | URL do dataset no Power BI |
   | `<ID_PROMPT_*>` | Selecionando o prompt na ação "Executar uma solicitação" do AI Builder |
   | `<ID_SITE_SHAREPOINT>`, `<ID_DRIVE_SHAREPOINT>`, `<ID_ARQUIVO_EXCEL_FEEDBACK>`, `<ID_TABELA_EXCEL_FEEDBACK>` | Selecionando o arquivo na ação "Adicionar uma linha em uma tabela" |

4. **Excel de feedback**: crie uma tabela com as colunas `Pergunta`, `Respostas` e `Acao`.
5. **Copilot Studio**: crie o agente, cole as instruções de `instrucoes-agente.md` e recrie os tópicos a partir dos YAML (editor de código do tópico). Depois, ajuste os `flowId` para os IDs dos fluxos no seu ambiente.

> O prefixo `copilots_header_f4b98` nos YAML é o nome interno do agente original. Ao recriar, ele muda para o nome do seu agente.

---

## 🛠️ Tecnologias

Microsoft Copilot Studio · Power Automate · AI Builder (prompts personalizados) · Power BI (DAX) · Excel Online / SharePoint · Adaptive Cards

---

## 🗺️ Próximos passos

- [ ] Tópico **Processos**: a opção já está no menu, mas ainda não leva a um tópico próprio.
- [ ] Gerar os meses em português nos fluxos (`formatDateTime(..., 'MMMM', 'pt-BR')`), para casar com a coluna `[Periodo]`.
- [ ] Passar o contexto também para o gerador DAX, para que perguntas de acompanhamento ("e o realizado?") identifiquem o projeto.
- [ ] Limitar o tamanho do histórico em `VarContexto` às últimas trocas.
- [ ] Ordenar os meses cronologicamente nas consultas, em vez de alfabeticamente.
