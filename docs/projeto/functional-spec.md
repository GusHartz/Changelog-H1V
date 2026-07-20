# Especificação Funcional — Changelog H1VE

## Capacidades centrais

O produto é uma **página de changelog estática**, publicada por commit, sem painel administrativo e sem banco de dados. A fonte da verdade é um conjunto de arquivos versionados no repositório.

- **Listagem de versões**
  - Renderiza todas as versões da mais recente para a mais antiga.
  - Cada versão exibe: número, data, tipo (`novidade` ou `correção`) e a lista de itens que mudaram.
  - Ordenação por data decrescente, com desempate por número de versão.

- **Filtro por tipo**
  - Permite ao leitor ver apenas `novidade`, apenas `correção` ou todas.
  - Filtro aplicado no cliente, sem recarregar a página.
  - Estado do filtro refletido na URL (query string) para permitir compartilhar links filtrados. **[SUPOSIÇÃO — revisar]**

- **Feed RSS**
  - Endpoint estático (`/rss.xml`) gerado no build, com uma entrada por versão.
  - Cada entrada contém título (número + tipo), data de publicação e o conteúdo dos itens.

- **Tema e responsividade**
  - Tema escuro coerente com a marca H1VE, legível no celular.
  - Layout responsivo verificado em desktop e mobile.

- **Publicação por commit**
  - Adicionar/editar uma versão = editar um arquivo de dados (ex.: `content/versions/*.md` ou `.json`) e fazer commit. **[SUPOSIÇÃO — revisar]**
  - O build regenera a página e o feed; deploy disparado pelo merge na `main`.

### Separação de responsabilidades

- **Dados** (`content/`): fonte declarativa das versões — sem lógica.
- **Lib de domínio** (`lib/changelog`): parsing, validação de schema, ordenação e transformação em modelo de exibição. Toda regra vive aqui.
- **Geração de feed** (`lib/rss`): consome o modelo já validado; não relê arquivos brutos.
- **UI** (páginas/componentes): apenas apresenta o modelo pronto; não parseia nem ordena.

### Validação de conteúdo (baseline de qualidade dos dados)

- Schema obrigatório por versão: `version` (semver), `date` (ISO 8601), `type` (`novidade`|`correção`), `items` (lista não vazia).
- Build **falha** se qualquer arquivo violar o schema — impede publicar changelog quebrado.
- Erros de build reportam o arquivo e o campo inválido, sem expor caminhos internos ou stack ao usuário final.

### Baseline de segurança

Aplicável mesmo sem backend nem autenticação de usuário final:

- **Sem segredos hardcoded**: tokens de deploy/CI apenas em variáveis de ambiente do provedor. **[SUPOSIÇÃO — revisar]**
- **Menor privilégio**: workflow de deploy com permissões mínimas de repositório.
- **Saída sanitizada**: itens de changelog escapados na renderização e no RSS para evitar injeção de HTML/XML.
- **Erros genéricos**: página de erro sem detalhes técnicos.

## Por tipo de usuário

### Usuário atual da H1VE
> Quer saber o que mudou e se o que o incomodava foi resolvido.

- Vê a versão mais recente no topo, com itens claros e datados.
- Usa o filtro `correção` para localizar rapidamente o que foi consertado.
- Distingue novidade de correção pelo rótulo de tipo visível em cada versão.

### Prospect avaliando o produto
> Usa o changelog como prova de que o time entrega com regularidade.

- Percebe cadência: datas visíveis e histórico contínuo da mais recente à mais antiga.
- Lê no celular com o tema escuro legível, sem depender de login.
- Pode assinar o RSS para acompanhar a evolução sem visitar a página.

### Founder (quem publica)
> Precisa que publicar uma versão custe um commit, não um processo.

- Publica editando um arquivo e commitando — sem painel, sem banco.
- Recebe feedback imediato: o CI valida o schema e falha cedo se o conteúdo estiver malformado.
- Não gerencia infra do feed: RSS é regenerado automaticamente no build.

## Gates de qualidade

O fluxo de entrega segue o padrão H1VE, com controle por board e sign-offs obrigatórios.

### Fluxo de trabalho

1. **Card primeiro**: todo trabalho nasce como card no board.
2. **Spec aprovada**: nada começa antes da spec do card ser aprovada.
3. **Branch por card**: o PR abre a partir da branch do card e move o estágio automaticamente.
4. **CI a cada PR**: o pipeline roda em todo PR e precisa passar.
5. **Duplo sign-off**: QA e Data assinam antes do merge.
6. **Merge do arquiteto**: o merge na `main` é responsabilidade do arquiteto.

### O que o CI verifica

- **Build** conclui sem erros.
- **Validação de schema** de todas as versões (falha bloqueia o merge).
- **Lint / formatação** do código e dos dados. **[SUPOSIÇÃO — revisar]**
- **Geração do RSS** sem erros de serialização.

> Não há suíte de testes automatizada neste escopo. A verificação funcional é manual (abaixo). Recomenda-se adicionar teste automatizado da lib de domínio (parsing, ordenação, filtro) assim que houver lógica que justifique. **[SUPOSIÇÃO — revisar]**

### Verificação manual de QA (checklist)

- [ ] Página abre corretamente no **desktop**.
- [ ] Página abre corretamente no **celular** (responsividade e legibilidade).
- [ ] **Filtro por tipo** funciona (novidade, correção, todas).
- [ ] **Tema** coerente com a marca e legível.
- [ ] Versões em ordem **mais recente → mais antiga**.
- [ ] Feed **RSS** carrega e reflete as versões publicadas.

### Sign-offs

- **QA**: executa o checklist manual e assina.
- **Data**: valida integridade e consistência do conteúdo (datas, tipos e versionamento corretos) e assina.
- **Arquiteto**: confirma gates aprovados e faz o merge na `main`, disparando o deploy.