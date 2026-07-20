> ⚠️ Este roadmap é um ponto de partida. Ele evolui conforme você ou a IA identificam novas necessidades — adicione, edite ou remova itens a qualquer momento. A fila viva de trabalho é o **board** (via `h1ve status`), não este documento.

# Roadmap — Changelog Estático

## Contexto

Página estática de changelog publicada por commit (sem painel, sem banco). Conteúdo versionado no repositório, buildado no CI e servido como site estático. Este roadmap fatia o escopo em fases; cada item é uma spec independente, priorizada e dimensionada para time solo.

---

## Fases

### Fase 1 — Fundação e Publicação
Base técnica que torna qualquer conteúdo publicável. Sem ela, nada vai ao ar.

- **SPEC-01 — Modelo de dados do changelog**
  Formato canônico de cada versão em arquivo (Markdown com frontmatter ou JSON/YAML): `numero`, `data`, `tipo` (`novidade` | `correcao`), `itens[]`. Schema validado no build. Regra de parsing/validação isolada em lib (`lib/changelog`), fora de qualquer camada de apresentação.
  *[SUPOSIÇÃO — revisar]* Markdown + frontmatter, um arquivo por versão em `content/releases/`.

- **SPEC-02 — Pipeline de build e publicação por commit**
  Geração do site estático a partir dos arquivos de conteúdo. Publicação automática no push/merge à `main`. Sem servidor de aplicação, sem banco.
  *[SUPOSIÇÃO — revisar]* Static Site Generator (Astro/Eleventy) + deploy em host estático (Vercel/Netlify/Pages).

- **SPEC-03 — Pipeline de CI (gates de qualidade)**
  Gates obrigatórios antes do merge: validação de schema dos arquivos de versão, lint, build sem erros. PR bloqueado se qualquer gate falhar. Nenhum segredo hardcoded — tokens de deploy em variáveis de ambiente do CI.

### Fase 2 — Experiência Principal
Entrega o valor central: ver as versões.

- **SPEC-04 — Listagem de versões (mais recente → mais antiga)**
  Renderização estática da lista ordenada por data decrescente. Cada card exibe número, data, tipo e itens. Ordenação como regra pura na lib; UI apenas apresenta o resultado já ordenado.

- **SPEC-05 — Tema escuro da marca + responsividade mobile**
  Design system escuro coerente com a marca. Contraste legível (WCAG AA). Layout fluido priorizando leitura no celular.
  *[SUPOSIÇÃO — revisar]* Tokens de cor/tipografia centralizados; teste visual em breakpoints 360px / 768px / 1280px.

### Fase 3 — Descoberta e Distribuição
Amplia alcance e usabilidade sobre a base já publicada.

- **SPEC-06 — Filtro por tipo (novidade / correção)**
  Filtro client-side sobre a lista já renderizada, sem chamada de rede. Estado refletido na URL (query param) para compartilhamento e deep-link. Lógica de filtragem em módulo próprio, testável.

- **SPEC-07 — Feed RSS**
  Feed gerado no build a partir do mesmo modelo de dados canônico (fonte única de verdade). Validado contra spec RSS 2.0 no CI. Entradas na mesma ordem da listagem.

### Fase 4 — Robustez e Acessibilidade
Endurecimento antes de considerar concluído.

- **SPEC-08 — Baseline de segurança do site estático**
  Cabeçalhos de segurança (`Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`), HTTPS forçado. Como não há autenticação nem input de usuário no runtime, o vetor principal é o conteúdo publicado: sanitização do Markdown no build para impedir injeção de HTML/script vindo dos arquivos de versão.
  *[SUPOSIÇÃO — revisar]* Sanitização via allowlist no parser de Markdown.

- **SPEC-09 — Acessibilidade e SEO**
  Landmarks semânticos, foco visível, navegação por teclado, `alt` em imagens, metadados (`title`, `description`, Open Graph). Auditoria Lighthouse ≥ 90 como gate opcional no CI.

---

## Prioridades

| Prioridade | Specs | Justificativa |
|---|---|---|
| **P0 — Bloqueante** | SPEC-01, SPEC-02, SPEC-03 | Sem modelo de dados, publicação e CI, nada é entregável nem confiável. |
| **P1 — Núcleo de valor** | SPEC-04, SPEC-05 | Ver as versões, legível no celular, é o produto mínimo. |
| **P2 — Diferenciais do escopo** | SPEC-06, SPEC-07 | Filtro e RSS estão no escopo; agregam valor sobre a base estável. |
| **P3 — Endurecimento** | SPEC-08, SPEC-09 | Segurança, acessibilidade e SEO fecham a qualidade antes de fechar o projeto. |

Regra de corte: uma spec só entra em desenvolvimento quando todas as suas dependências (fase anterior) estão merged na `main` com gates verdes.

---

## Considerando o time

**Projeto solo — Gustavo Hartz acumula todos os papéis.** O método permite o acúmulo de sign-off; o risco é o viés do revisor ser o próprio autor. Ritual e ferramentas compensam:

- **Founder** define o que entra e aprova cada spec antes do desenvolvimento.
- **Dev** implementa com apoio de IA no editor; uma spec por PR (fatias pequenas, revisáveis).
- **QA + Data (acumulado)** faz o duplo sign-off no PR — checklist explícito por spec para forçar revisão consciente, não automática.
- **Architect** faz o merge final na `main`; nenhum push direto à `main`.

Implicações no roadmap:

- **Fatiamento fino:** cada spec cabe em uma sessão de trabalho, minimizando contexto acumulado e facilitando o auto-review.
- **CI como par de revisão:** os gates da SPEC-03 (schema, lint, build, sanitização) substituem parte do olhar humano ausente. O CI é o segundo revisor que o time solo não tem.
- **Sequência linear:** sem paralelismo real de pessoas, as fases são executadas em ordem; P0 → P1 → P2 → P3.
- **Baixa operação:** ausência de painel e banco reduz superfície de manutenção — coerente com a capacidade de um time de uma pessoa.

*[SUPOSIÇÃO — revisar]* Checklist de sign-off padrão por PR: schema válido · build verde · lint limpo · contraste/mobile conferidos (quando aplicável) · sem segredo no diff.