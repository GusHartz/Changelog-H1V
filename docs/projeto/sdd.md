# Especificação Técnica (SDD) — Changelog Estático

## Stack / Fundação técnica

- **Linguagens:** HTML, CSS e JavaScript puros (ES moderno). Sem framework, sem bundler, sem etapa de build.
- **Estrutura:** três arquivos servíveis por qualquer host estático (`index.html`, `style.css`, `script.js`). *[SUPOSIÇÃO — revisar: nomes dos arquivos]*
- **Conteúdo das versões:** lista de objetos declarada dentro do próprio script. Publicar = acrescentar um objeto e commitar.
- **Feed RSS:** arquivo estático editado à mão (`feed.xml`), servido junto com a página. *[SUPOSIÇÃO — revisar]*
- **Hospedagem:** Vercel, deploy contínuo a partir do repositório GitHub (push na `main` → produção).
- **Justificativa:** o conteúdo muda poucas vezes por semana. Zero dependências elimina superfície de atualização quebrada e custo de manutenção; a simplicidade é o recurso mais valioso do projeto.

## Decisões-chave

| Decisão | Escolha | Justificativa |
|---|---|---|
| Framework | Nenhum | Volume de conteúdo não justifica; evita build e churn de dependências. |
| Build | Nenhum | Três arquivos servem direto; menos peças = menos falhas. |
| Fonte de conteúdo | Lista no `script.js` | Publicar via commit mantém versionamento e histórico grátis no Git. |
| Hospedagem | Vercel + GitHub | CI/CD nativo, deploy automático, HTTPS gratuito. |
| RSS | Arquivo estático manual | Aceito por ora; se a manutenção manual doer, migra-se para script de build — **nunca** para um servidor. |

**Separação de responsabilidades** (aplicada mesmo sem framework):
- **Dados** (`script.js`, lista de versões): fonte única de verdade do conteúdo, isolada da renderização.
- **Renderização/lógica de apresentação** (`script.js`, funções de UI): monta o DOM, filtro e tema a partir dos dados.
- **Apresentação pura** (`style.css` + `index.html`): estrutura e estilo, sem lógica.
- Regra: dado e renderização não se misturam — a lista é declarativa, a UI só a consome. *[SUPOSIÇÃO — revisar: separar `data.js` de `script.js` se a lista crescer]*

## Modelo de segurança

Baseline aplicado na ordem **autenticação → autorização → validação de input**, adaptado a um site estático somente-leitura sem backend:

- **Autenticação/Autorização (do pipeline):** escrita ao repositório restrita por permissões do GitHub; merge na `main` exclusivo do arquiteto (menor privilégio). Não há autenticação de usuário final — o site é público e read-only.
- **Validação de input:** todo conteúdo dinâmico da lista deve ser inserido no DOM via `textContent` / criação de nós, **nunca** `innerHTML` com dados concatenados, prevenindo XSS caso o conteúdo passe a vir de fonte externa. *[SUPOSIÇÃO — revisar: confirmar ausência de `innerHTML` no render]*
- **Sem segredos:** o projeto não possui chaves; nenhuma credencial hardcoded. Configurações sensíveis futuras (se houver) via variáveis de ambiente da Vercel.
- **Cabeçalhos de segurança:** definir `Content-Security-Policy` restritiva, `X-Content-Type-Options: nosniff` e `Referrer-Policy` via `vercel.json`. *[SUPOSIÇÃO — revisar]*
- **Erros genéricos:** por ser estático, não há stack traces expostos; garantir que não haja `console.log` de dados internos em produção.

## Gates de qualidade

### CI (a cada PR)
Roda automaticamente e **precisa passar** antes de qualquer sign-off:
- **Lint HTML/CSS/JS** (ex.: `htmlhint`, `stylelint`, `eslint`) — garante consistência e pega erros óbvios.
- **Validação do feed RSS** (well-formed XML). *[SUPOSIÇÃO — revisar]*
- **Grep de segurança:** falha se detectar `innerHTML` com concatenação ou segredos literais. *[SUPOSIÇÃO — revisar]*
- **Preview deploy da Vercel** gerado para inspeção visual.

### Fluxo de trabalho
1. Todo trabalho nasce como **card no board**; só começa após **spec aprovada**.
2. PR aberto a partir da branch do card **move o estágio automaticamente**.
3. CI verde é pré-requisito para revisão.

### Duplo sign-off (obrigatório antes do merge)
- **QA (verificação manual):** abrir o preview no **desktop e no celular**, conferir o **filtro** e o **tema claro**.
- **Data:** validar exatidão do conteúdo publicado (versão, datas, itens do changelog) contra a release correspondente.

### Merge do arquiteto
- Merge na `main` é **exclusivo do arquiteto**, somente com CI verde + ambos os sign-offs.
- Deploy em produção ocorre automaticamente após o merge.

## Testes e harness

- **Estado atual:** não há suíte automatizada; verificação de QA é **manual** conforme checklist acima.
- **Onde há lógica crítica** — filtro e alternância de tema — recomenda-se introduzir testes leves sem quebrar o "zero build":
  - Testes de função pura (filtro) executáveis via runner nativo (`node --test`) sobre a lógica extraída em módulo. *[SUPOSIÇÃO — revisar]*
  - Smoke test de renderização com um harness mínimo (ex.: `playwright` como devDependency isolada de CI, sem afetar o runtime). *[SUPOSIÇÃO — revisar: adotar apenas se o custo de manutenção manual crescer]*
- **Checklist de QA versionado** no repositório (`QA-CHECKLIST.md`), garantindo que a verificação manual seja reproduzível e auditável.

## Riscos técnicos

| Risco | Impacto | Mitigação |
|---|---|---|
| **Changelog envelhecer** | Página desatualizada comunica o oposto do objetivo. | Publicar o changelog **no mesmo PR da release**; PR de release não faz merge sem o item de changelog. |
| **RSS dessincronizar da página** | Feed e página divergem por serem dois arquivos manuais. | Aceito por ora. Escalonamento: **script de build** que gera o RSS a partir da lista — nunca um servidor. Validação de XML no CI reduz erro de formato. |
| **Escopo inchar até virar blog** | Perda de simplicidade e foco. | Seção "fora do escopo" explícita; qualquer card que ultrapasse o changelog é barrado na aprovação da spec. |
| **Ausência de testes automatizados** | Regressões silenciosas em filtro/tema. | Checklist de QA obrigatório no sign-off; testes leves de lógica pura *[SUPOSIÇÃO — revisar]*. |
| **Risco técnico geral: baixo** | — | Sem dependências, não há atualização quebrando nada; superfície de falha limitada a HTML/CSS/JS próprios. |