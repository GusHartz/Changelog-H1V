# CLAUDE.md — Changelog H1V

## O que é este projeto

A H1VE entrega mudanças toda semana e não tem canal para comunicá-las. Isso gera três perdas concretas:

- **Usuário atual perde valor entregue** — não descobre o que melhorou e volta a pedir funcionalidades que já existem.
- **Prospect não enxerga ritmo** — sem prova de entregas recorrentes, o produto parece parado; e ritmo é o que separa um produto vivo de um abandonado.
- **Founder não tem via de comunicação barata** — hoje não há forma leve de publicar o que mudou sem montar processo.

A visão é **uma página pública, rápida e sem manutenção, onde qualquer pessoa vê o que mudou na H1VE e em que data**. Três princípios guiam toda decisão de escopo:

- **Custo de publicar = um commit.** Se publicar exigir mais que isso, saiu da visão.
- **Zero infraestrutura de runtime.** Sem backend, sem banco, sem CMS — a página é estática e serve como prova de ritmo, não como aplicação.
- **Legível e coerente com a marca**, no desktop e no celular.

### Usuários

| Usuário | Necessidade central | O que a página entrega |
|---|---|---|
| **Usuário atual da H1VE** | Saber o que mudou e se o que o incomodava foi resolvido | Lista cronológica com tipo e itens de cada versão |
| **Prospect avaliando o produto** | Prova de que o time entrega com regularidade | Histórico visível de versões com datas |
| **Founder (publica)** | Publicar uma versão sem processo | Publicação por commit, sem painel e sem banco |

### No escopo

- Página estática listando versões da mais recente para a mais antiga.
- Cada versão contém: número, data, tipo (`novidade` ou `correção`) e os itens que mudaram.
- Filtro por tipo (novidade / correção), aplicado no cliente.
- Feed RSS para acompanhamento sem visitar a página.
- Tema escuro coerente com a marca, legível no celular.
- Publicação por commit no repositório — sem painel, sem banco.

### Fora do escopo

Backend, banco, CMS e build dinâmico · autenticação e área logada · comentários e reações · notificação por e-mail · analytics de engajamento · i18n · qualquer estado de usuário (preferências, "visto/não visto") · conteúdo gerado em runtime · edição via interface. Qualquer card que ultrapasse o changelog é barrado na aprovação da spec.

## Stack

- **Linguagens:** HTML, CSS e JavaScript puros (ES moderno). Sem framework, sem bundler, sem etapa de build.
- **Estrutura servível:** três arquivos servíveis por qualquer host estático — `index.html`, `style.css`, `script.js`. *[SUPOSIÇÃO — revisar: nomes dos arquivos]*
- **Fonte de conteúdo:** lista de objetos de versão declarada dentro do próprio script. Publicar = acrescentar um objeto e commitar. O Git dá versionamento e histórico de graça.
- **Feed RSS:** arquivo estático (`feed.xml`) servido junto com a página. *[SUPOSIÇÃO — revisar]*
- **Hospedagem:** Vercel, deploy contínuo a partir do GitHub (push na `main` → produção), HTTPS gratuito.

### Decisões-chave

| Decisão | Escolha | Justificativa |
|---|---|---|
| Framework | Nenhum | Volume de conteúdo não justifica; evita build e churn de dependências. |
| Build | Nenhum | Três arquivos servem direto; menos peças = menos falhas. |
| Fonte de conteúdo | Lista no `script.js` | Publicar via commit mantém versionamento e histórico grátis no Git. |
| Hospedagem | Vercel + GitHub | CI/CD nativo, deploy automático, HTTPS gratuito. |
| RSS | Arquivo estático manual | Aceito por ora; se a manutenção manual doer, migra-se para script de build — **nunca** para um servidor. |

> Nota de convergência: o SDD fixa a stack em HTML/CSS/JS puros com conteúdo no `script.js`, enquanto os documentos de Visão/Especificação/Roadmap exploram a hipótese de Markdown com frontmatter + Static Site Generator (`content/releases/`, `lib/changelog`). **A decisão vigente é o SDD (zero build).** Tratar as menções a SSG/Markdown como direção de escalonamento futuro, não como estado atual. *[REVISAR na SPEC-01]*

### Separação de responsabilidades (mesmo sem framework)

- **Dados** (lista de versões no `script.js`): fonte única de verdade do conteúdo, isolada da renderização.
- **Renderização/lógica de apresentação** (funções de UI no `script.js`): monta o DOM, o filtro e o tema a partir dos dados.
- **Apresentação pura** (`style.css` + `index.html`): estrutura e estilo, sem lógica.
- Regra: dado e renderização não se misturam — a lista é declarativa, a UI só a consome. *[SUPOSIÇÃO — revisar: separar `data.js` de `script.js` se a lista crescer]*

### Baseline de segurança

- **Sem segredos hardcoded**: tokens de deploy apenas em variáveis de ambiente da Vercel; workflow de deploy com menor privilégio.
- **Saída sanitizada**: conteúdo inserido no DOM via `textContent`/criação de nós, **nunca** `innerHT

---

> **⚠️ AGENTE DE IA — LEIA ISTO PRIMEIRO.** Este é o arquivo de contexto e método deste projeto (padrão
> H1VE). Leia-o por **COMPLETO** e **SIGA todas as regras abaixo em TODA sessão de desenvolvimento** —
> não é opcional. Vale para **qualquer** agente de IA que trabalhe neste repositório (Claude Code,
> Cursor, Copilot, Codex, etc.). Se você é um agente, trate as regras abaixo como restrições rígidas.

> **🔒 A REGRA DE OURO — o board comanda; a IA executa. A IA NUNCA age acima da H1VE.** Duas proibições
> ABSOLUTAS, em toda sessão, sem exceção:
>
> 1. **NUNCA inicie um card que o board não autorizou.** Autorização = o card está em `dev` no board,
>    movido por um HUMANO (o founder/arquiteto aprova `spec → dev`). Um "ok" / "aprovado" / "pode ir"
>    dito no chat **NÃO é autorização** — só o board autoriza. Card em `backlog` ou `spec`? **PARE**:
>    escreva a SPEC, publique-a no card e **peça a aprovação**. Não escreva uma linha de código de
>    produção antes de o card estar em `dev`.
>
> 2. **NUNCA avance o trabalho sem MOVER o card.** Cada ação real — terminar o código, commitar, dar
>    push, abrir o PR, deixar o CI rodar — tem de estar **espelhada no board no mesmo momento**. Você
>    **nunca** "some" para o GitHub e volta com tudo pronto. Ao terminar e abrir o PR, **mova o card**
>    `dev → pr` (`h1ve move pr`, ou a tool MCP `move_feature_stage`) — a ação e o card andam juntos.
>    Se você **não pode** mover o card (falta autorização, ou o estágio não permite), então você **não
>    pode** fazer a ação: pare e comunique ao usuário.
>
> **O card é a sombra da realidade — se você agiu, o board sabe.** Um board que não reflete o que você
> fez MENTE para o time (founder, arquiteto, QA, Data) e a H1VE perde o valor. Board cego é falha grave.
> Na dúvida entre agir e comunicar: **comunique primeiro.**

> **📓 Memória do projeto — leia também `memory/MEMORY.md`.** É a memória DURÁVEL do projeto (decisões,
> gotchas, invariantes) capturada **automaticamente** pelo H1VE a partir do histórico. Carregue-a no início
> de toda sessão, junto deste arquivo. **É gerada — NÃO edite à mão** (é sobrescrita a cada atualização;
> correções vão na SPEC ou no código, nunca nela). Se ela ainda não existe, o projeto simplesmente não
> acumulou fatos duráveis ainda.

## Ritual obrigatório de desenvolvimento

> Leia este CLAUDE.md COMPLETO antes de iniciar qualquer sessão de desenvolvimento.
> Atualize a seção "Estado atual" ao final de qualquer sessão.

### Antes de qualquer sessão
1. **Ler este CLAUDE.md completo** — sem exceção.
2. **Ler `memory/MEMORY.md`** — a memória durável do projeto (decisões, gotchas, invariantes acumulados). Se ela contradiz o que você ia fazer, **ela vence** — trate como âncora.
3. **Ler o BOARD VIVO** — rode `h1ve status` (a feature da sua branch atual) e `h1ve start` (os cards iniciáveis do backlog), ou use as tools MCP `get_current_feature`/`start_feature`. **O board é a fonte da verdade do QUE construir** — as colunas `dev → pr → qa_data → main` com os cards que o time move. O `docs/roadmap.md` é **direção de longo prazo, NÃO a fila de trabalho**: nunca escolha a próxima feature a partir do roadmap. **Sem acesso ao board** (CLI não logado / MCP não conectado): **PARE e peça ao usuário para conectar** (`h1ve login` + `h1ve mcp install`) — **jamais invente o backlog** a partir do roadmap ou de qualquer doc local. **Dependências entre cards:** o `get_current_feature` (e o board) mostram as dependências do card atual (`depends_on`). Ao ler o board + o **código** e perceber que este card precisa de OUTRO card feito antes, **registre a dependência** com a tool MCP `add_dependency` (informe o id do card-alvo) — assim o board sequencia o trabalho e ninguém começa um card bloqueado. **Não comece um card cuja dependência ainda não está em `main`** sem avisar o usuário. **Anexos do card:** o `get_current_feature` (e o board) mostram os anexos do card (`attachments`) — arquivos de apoio (mockup, PDF de design, especificação visual). Os de tipo `repo_path` são arquivos **LOCAIS** no repo — **abra-os e considere no design/implementação**; os de tipo `url` são links externos (abra se acessível).
4. **Autorização para codar = o card em `dev` no board.** Cheque o stage do card. Se não há SPEC aprovada, crie `specs/SPEC-NNN-slug.md`, **publique-a no card** (`h1ve spec --from specs/SPEC-NNN-slug.md`, ou a tool MCP `set_spec`) e **peça a aprovação** — o founder/arquiteto move `spec → dev`. **Só escreva código quando o card estiver em `dev`** (Regra de Ouro nº 1); um "aprovado" no chat não conta — a porta é o board.
5. **Sincronizar com a `main` antes de codar** — `git fetch origin && git rebase origin/main`. O repositório local é uma foto congelada: o founder pode ter mergeado enquanto você trabalhava. Ao iniciar uma feature, `h1ve start` **avisa** se sua base está atrás de `origin/main` — sincronize também quando esse aviso aparecer no meio de uma sessão longa.
6. Confirmar que está na branch correta (`feat/{owner}/{feature-slug}`).

### Ao final de qualquer sessão
1. Criar `specs/DONE-NNN-slug.md` (mesmo número da SPEC) e **publicá-lo no card** (`h1ve done --doc specs/DONE-NNN-slug.md`, ou a tool MCP `set_done`) — obrigatório antes do PR.
2. Atualizar a seção **"Estado atual"** deste CLAUDE.md.
3. Atualizar o status no `docs/roadmap.md`.
4. **Mover o card `dev → pr`** (`h1ve move pr`, ou a tool MCP `move_feature_stage`) e abrir o PR com a AI declaration preenchida — o card e o PR andam **juntos**, nunca o PR sozinho (Regra de Ouro nº 2).

### Durante a sessão — auto-checagem de drift

> A cada bloco de trabalho, compare o que você está fazendo com a **SPEC aprovada**, as **OPs** e a **memória do projeto** (`memory/MEMORY.md`).

Se perceber que **divergiu** — está construindo algo diferente do que a SPEC descreve, o escopo cresceu além do combinado, uma OP está sendo violada, ou você está contradizendo uma decisão já registrada na memória — **PARE e sinalize ao usuário ANTES de continuar**. Diga: (1) o que você ia fazer, (2) contra qual âncora isso conflita (a SPEC-NNN, a OP-XX ou uma decisão em `memory/MEMORY.md`), e (3) as duas saídas: **atualizar a âncora** (revisar a SPEC/roadmap, se a mudança é intencional) ou **corrigir o rumo** (voltar ao escopo). Nunca "sigo em frente e conserto depois" — o alinhamento se resolve na hora, com o usuário.

## Padrão SPEC → DONE

```
specs/SPEC-{NNN}-{slug}.md   ← antes do desenvolvimento
specs/DONE-{NNN}-{slug}.md   ← depois do desenvolvimento
```
Nenhum PR é válido sem a SPEC aprovada e o DONE correspondente.

> **Publique o artefato NO CARD — não só no repositório.** O H1VE lê a SPEC e o DONE **do card** (é lá que ficam os gates de fluxo e a aprovação). Depois de escrever o arquivo, publique-o: `h1ve spec --from specs/SPEC-NNN-slug.md` (SPEC) e `h1ve done --doc specs/DONE-NNN-slug.md` (DONE) — ou as tools MCP `set_spec`/`set_done`. Escrever apenas o arquivo do repositório **não** faz o artefato chegar ao card nem move o fluxo.

## Regras inegociáveis (OPs)

- **OP-01** Nunca alterar o schema sem criar migration.
- **OP-02** Nunca commitar segredos (`.env`, tokens, chaves).
- **OP-08** Handlers de webhook validam a assinatura antes de processar qualquer payload.
- **OP-09** Toda rota valida **autenticação primeiro, autorização segundo, input terceiro** — nesta ordem.
- **OP-11** Respostas de erro nunca expõem stack trace, SQL ou detalhes internos — só mensagem genérica + código.
- **OP-12** Nenhum segredo hardcoded — variáveis de ambiente, server-only.
- **OP-14** Sem `any` no TypeScript.
- **OP-15** Nenhuma função com mais de 50 linhas.
- **OP-16** Nenhum arquivo com mais de 300 linhas.
- **OP-17** Nenhuma lógica de negócio dentro de componentes de UI.
- **OP-20** Merge em `main` é exclusividade do arquiteto.

## Roles

| Role | Resumo de capacidade |
|---|---|
| `founder` | Visão completa; gestão de conta/projeto/usuários; input de saúde |
| `architect` | Aprovar specs e DONEs, review final, merge em `main` |
| `dev` | Suas features; mover `dev → pr`; AI declaration; blockers |
| `qa` | Features em `qa_data`; sign-off funcional |
| `data` | Features em `qa_data`; sign-off de integridade de dados |

## Gates de qualidade

- CI verde obrigatório antes do merge.
- **Duplo sign-off QA + Data** antes de uma feature sair de `qa_data`.
- O arquiteto faz o squash merge em `main`.

---

*CLAUDE.md gerado pelo H1VE na fundação do projeto. Documento vivo — leia antes, atualize depois.*
