# Visão & Escopo — Changelog Público H1VE

## Problema

A H1VE entrega mudanças toda semana e não tem canal para comunicá-las. Isso gera três perdas concretas:

- **Usuário atual perde valor entregue**: não descobre o que melhorou e volta a pedir funcionalidades que já existem.
- **Prospect não enxerga ritmo**: sem prova de entregas recorrentes, o produto parece parado — e ritmo é o que separa um produto vivo de um abandonado.
- **Founder não tem via de comunicação barata**: hoje não há forma leve de publicar o que mudou sem montar processo.

## Visão

Uma página pública, rápida e sem manutenção, onde qualquer pessoa vê **o que mudou na H1VE e em que data**.

Direção única que guia toda decisão de escopo:

- **Custo de publicar = um commit.** Se publicar exigir mais que isso, saiu da visão.
- **Zero infraestrutura de runtime.** Sem backend, sem banco, sem CMS — a página é estática e serve como prova de ritmo, não como aplicação.
- **Legível e coerente com a marca**, no desktop e no celular.

## Usuários

| Usuário | Necessidade central | O que a página entrega |
|---|---|---|
| **Usuário atual da H1VE** | Saber o que mudou e se o que o incomodava foi resolvido | Lista cronológica com tipo e itens de cada versão |
| **Prospect avaliando o produto** | Prova de que o time entrega com regularidade | Histórico visível de versões com datas |
| **Founder (publica)** | Publicar uma versão sem processo | Publicação por commit, sem painel e sem banco |

## No escopo

- **Página estática** listando versões da mais recente para a mais antiga.
- **Cada versão contém**: número, data, tipo (`novidade` ou `correção`) e os itens que mudaram.
- **Filtro por tipo** (novidade / correção).
- **Feed RSS** para acompanhamento sem visitar a página.
- **Tema escuro coerente com a marca**, legível no celular.
- **Publicação por commit** no repositório — sem painel, sem banco.

### Defaults técnicos [SUPOSIÇÃO — revisar]

O Canvas não fixa stack nem formato de conteúdo; propostas alinhadas à visão "custo = um commit":

- **Fonte de conteúdo**: arquivos Markdown versionados (`/changelog/*.md`), um por versão, com front-matter (`versao`, `data`, `tipo`). O Markdown é a interface de publicação do founder.
- **Geração**: site estático gerado em build no CI (ex.: Astro/Next export ou gerador estático equivalente), publicado em hospedagem estática (ex.: Vercel/Netlify/Pages).
- **Validação de conteúdo** (regra de negócio isolada em lib, não na camada de renderização):
  - Front-matter obrigatório e `tipo ∈ {novidade, correção}`.
  - `data` em formato ISO válido; `versao` única e ordenável.
  - Build **falha** (não publica) se um arquivo violar o schema — evita página quebrada em produção.
- **Separação de responsabilidades**:
  - `lib/` → parsing, validação e ordenação das versões.
  - Camada de geração/rotas → orquestra: lê arquivos, chama a lib, monta o modelo.
  - UI/templates → apenas apresentam; sem lógica de negócio.
- **Segurança (baseline, mesmo sem backend)**:
  - Conteúdo tratado como não confiável na renderização: **escape/sanitização de HTML** derivado de Markdown para evitar XSS na página pública.
  - **Nenhum segredo hardcoded**; tokens de deploy apenas em variáveis de ambiente do CI, com menor privilégio.
  - Sem endpoints dinâmicos = superfície de ataque mínima por design.
- **Qualidade / gates de CI**:
  - Lint + validação de schema do changelog como gate obrigatório.
  - Teste do validador de front-matter e do ordenador de versões (lógica crítica).
  - Duplo sign-off — **QA** (render e RSS íntegros) + **Data** (schema e integridade das versões) — e **merge pelo arquiteto**.

## Fora do escopo

Nada abaixo é necessário para a página cumprir o propósito; tudo pode entrar depois:

- **Backend, banco de dados, CMS e processo de build dinâmico.**
- **Autenticação e área logada.**
- **Comentários e reações.**
- **Notificação por e-mail.**
- **Métricas de leitura / analytics de engajamento.**
- **Versão em outro idioma (i18n).**

### Não-objetivos explícitos [SUPOSIÇÃO — revisar]

Para proteger a visão contra escopo incremental:

- **Nenhum estado de usuário** (preferências, "visto/não visto") — a página é pública e sem sessão.
- **Nenhum conteúdo gerado em runtime** — se exigir servidor ativo, está fora.
- **Sem edição via interface** — publicação é sempre por commit; qualquer painel de edição contraria a visão "custo = um commit".