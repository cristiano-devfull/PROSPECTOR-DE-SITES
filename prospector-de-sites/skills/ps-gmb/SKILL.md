---
name: ps-gmb
description: Diagnóstico e otimização do Google Meu Negócio: analisa concorrente líder, gera perfil otimizado, posts mensais e lista de leads GMB. Acione quando o usuário disser 'otimizar gmb', 'google meu negocio', 'perfil gmb', 'auditoria gmb' ou rodar /gmb.
---

Execute o diagnóstico e otimização do Google Meu Negócio seguindo EXCLUSIVAMENTE a skill `gmb`. NÃO use a skill `prospeccao-maps`.

## Preparação

1. Leia `prospector-config.json` na pasta de trabalho (`~/Projetos_/prospector-clientes`). Se não existir, oriente a rodar `/setup` primeiro.
2. Determine nicho e cidade: use os argumentos `argumentos fornecidos na mensagem do usuário` se informados; senão, pergunte ao usuário. Se vier de um lead já prospectado, use os dados do lead.
3. Pergunte se o cliente vai até o cliente (encanador, eletricista) OU o cliente vem até ele (clínica, restaurante) — isso define o alcance das áreas de atendimento.
4. **Criar pasta de saída**: antes de qualquer execução, criar a pasta `gmb/` na raiz da pasta de trabalho (`~/Projetos_/prospector-clientes`) (se não existir). Todos os arquivos gerados pelo `/gmb` devem ser salvos dentro de `gmb/`.

## Modo de execução

Verifique os argumentos `argumentos fornecidos na mensagem do usuário`:

- **Se contiver "diagnóstico"** → rode apenas o Modo 1 (só diagnóstico do concorrente)
- **Qualquer outro argumento** → rode o Modo 2 completo (diagnóstico + perfil otimizado + posts + leads)

## Execução — Parte 1: Diagnóstico do líder

Use as ferramentas do subagente browser do Antigravity ou scripts Playwright (carregue via ToolSearch se necessário) para abrir o Google e executar o fluxo completo descrito na skill `gmb`:

1. Buscar `[nicho] em [cidade]` no Google Maps
2. **IGNORAR** qualquer resultado com selo "Patrocinado", "Anúncio" ou "Ad"
3. Identificar a 1ª empresa ORGÂNICA do Map Pack (top 1)
4. **PARAR e confirmar com o usuário**: "O concorrente que vou analisar é [NOME]. Confirma?"
5. Só continuar após confirmação
6. Abrir o perfil completo e navegar por TODAS as abas (Sobre, Serviços, Produtos, Avaliações, Fotos)
7. Extrair os 7 campos: categorias, serviços, áreas de atendimento, produtos, avaliações, atributos e fotos

## Execução — Parte 2: Coleta de leads (posições 4 a 15)

Após o diagnóstico do top 1, voltar à lista de resultados do Maps e coletar **até 10 leads** nas posições 4 a 15 (ignorar top 3 e patrocinados). Para cada lead coletar:

| Campo | Fonte |
|-------|-------|
| slug | gerado: nome em kebab-case |
| nome | Maps |
| nicho | argumento informado |
| cidade | argumento informado |
| nota | Maps |
| avaliacoes | Maps |
| posicao | posição no Maps (4, 5, 6...) |
| telefone | Maps ou site |
| whatsapp | Site ou perfil Maps (formato 55DDDnúmero) |
| email | Site do negócio |
| temSite | "sim", "não" ou "linktree" |
| problemaGmb | ex: "sem descrição, sem serviços", "poucas fotos" |
| statusGmb | sempre "novo" para leads novos |

- Se não encontrar e-mail ou WhatsApp, registrar null e seguir
- Priorizar leads com GMB mais incompleto
- Nunca duplicar lead já existente

## Saída — Parte 1: Arquivos locais

Criar pasta `gmb/` na pasta de trabalho (`~/Projetos_/prospector-clientes`) (se não existir) e salvar dois arquivos:

### `gmb/gmb-[slug-nicho]-[slug-cidade].md`
1. Diagnóstico do concorrente líder + plano de ação
2. Perfil otimizado (categoria, serviços, descrição, áreas, fotos)
3. 4 posts mensais prontos com CTA e WhatsApp
4. Checklist de implementação

### `gmb/leads-gmb-[slug-nicho]-[slug-cidade].md`
Tabela markdown com os 10 leads coletados (posição, nota, contatos, problema GMB)

## Saída — Parte 2: Salvar leads no banco via API

Após gerar os arquivos, tentar salvar cada lead no banco local via API do dashboard.
Para cada lead coletado, fazer POST para `http://localhost:8765/api/leads-gmb`:

```
POST http://localhost:8765/api/leads-gmb
Content-Type: application/json

{
  "slug": "[slug-do-lead]",
  "nome": "[nome]",
  "nicho": "[nicho]",
  "cidade": "[cidade]",
  "nota": [nota],
  "avaliacoes": [numero],
  "posicao": [numero],
  "telefone": "[telefone ou null]",
  "whatsapp": "[55DDDnumero ou null]",
  "email": "[email ou null]",
  "temSite": "sim/não/linktree",
  "problemaGmb": "[descrição do problema]",
  "statusGmb": "novo"
}
```

- Se o servidor não estiver rodando (connection refused), avisar o usuário: "Dashboard offline — leads salvos apenas em gmb/leads-gmb-[slug].md. Rode o iniciar-dashboard para sincronizar depois."
- Se salvar com sucesso, confirmar: "✅ [N] leads salvos no banco — visíveis na aba GMB do dashboard"
- Nunca travar a execução por falha na API — os arquivos .md já garantem os dados

## Entrega final

```
✅ GMB gerado: gmb/gmb-[slug].md
✅ Leads salvos: gmb/leads-gmb-[slug].md — [N] contatos
✅ [N] leads no banco (aba GMB do dashboard)
```

Sugerir próximo passo: abrir o dashboard e na aba GMB clicar em WhatsApp para abordar os leads.

## Saída — Parte 3: Página de preview individual por lead

Para cada lead coletado que tiver WhatsApp, gerar uma página HTML de proposta individual em `gmb/preview-[slug-lead].html` usando o template `gmb-preview-template.html` da skill.

Substituir os placeholders:
- `{{NOME_CLIENTE}}` → nome do lead
- `{{WHATSAPP_PROSPECTOR}}` → WhatsApp do contratante do config (formato 55DDDnúmero)
- `{{WHATSAPP_PROSPECTOR_FORMATADO}}` → WhatsApp formatado (85) 98835-9720
- `{{NOME_PROSPECTOR}}` → nome do contratante do config
- `{{ITENS_ANTES}}` → lista dos problemas encontrados no GMB do lead (sem descrição, sem serviços, etc) em formato:
  `<div class="comp-item"><div class="ic x">✕</div><span>[problema]</span></div>`
- `{{ITENS_DEPOIS}}` → lista do que será entregue em formato:
  `<div class="comp-item"><div class="ic ok">✓</div><span>[melhoria]</span></div>`
- `{{CATEGORIAS}}` → tags HTML com as categorias sugeridas (principal com classe "principal")
- `{{DESCRICAO}}` → descrição otimizada gerada
- `{{N_SERVICOS}}` → número de serviços
- `{{SERVICOS}}` → lista de serviços em formato:
  `<div class="servico-item"><span class="si-nome">[nome]</span><span class="si-desc">[descrição]</span></div>`
- `{{AREAS}}` → tags HTML com as áreas de atendimento
- `{{FOTOS}}` → lista de orientações de fotos em tags
- `{{POSTS}}` → 4 cards de posts em formato:
  `<div class="post-card"><div class="post-semana">Semana N</div><div class="post-titulo">[título]</div><div class="post-texto">[texto]</div><div class="post-cta">→ [CTA]</div></div>`

Após gerar, atualizar a mensagem do WhatsApp no banco com o link da página:
`POST /api/leads-gmb/[slug]` com `{"urlPreview": "gmb/preview-[slug].html"}`

E atualizar a mensagem padrão do WhatsApp para incluir o link da página publicada (quando disponível).

## Pré-site no preview

Ao gerar o `gmb/preview-[slug].html`, verificar se existe `sites/[slug]/[slug].html` na pasta de trabalho (`~/Projetos_/prospector-clientes`):

- **Se existir** → substituir `{{URL_SITE_NOVO}}` pela URL pública do site (se publicado) ou pelo caminho local, e `{{PRESITE_CONTEUDO}}` por um `<iframe src="../../sites/[slug]/[slug].html"></iframe>`
- **Se não existir** → substituir `{{PRESITE_CONTEUDO}}` por uma mensagem: `<div style="padding:40px;text-align:center;color:var(--muted)">Site em preparação — rode /redesenhar para gerar.</div>` e `{{URL_SITE_NOVO}}` por `em preparação`

## Geração da landing page básica (quando não há site redesenhado)

Se o cliente não tiver `sites/[slug]/[slug].html`, gerar uma landing page básica usando os dados coletados do Maps e do perfil GMB. Substituir no template `<template id="landing-basica">`:

- `{{NICHO}}` → nicho do lead (ex: Nutricionista)
- `{{CIDADE}}` → cidade do lead
- `{{HEADLINE}}` → headline de benefício gerada com base no nicho (ex: "Nutrição que transforma sua saúde de verdade")
- `{{SUBHEADLINE}}` → frase curta sobre o diferencial (ex: "Atendimento personalizado em Fortaleza e online")
- `{{NOTA}}` → nota do Google Maps
- `{{AVALIACOES}}` → número de avaliações
- `{{WHATSAPP_CLIENTE}}` → WhatsApp do lead (formato 55DDDnúmero)
- `{{STRIP_ITEMS}}` → 3-4 diferenciais do nicho em formato `<div class="strip-item">📍 [diferencial]</div>`
- `{{SERVICOS_CARDS}}` → primeiros 6 serviços do perfil otimizado em formato card

Extrair o HTML gerado do `<template>`, salvar como `gmb/landing-[slug].html` e embedar no preview via iframe:
`<iframe src="landing-[slug].html" style="width:100%;height:500px;border:none;pointer-events:none"></iframe>`

Subir também o `gmb/landing-[slug].html` na VPS junto com o preview via `/publicar --gmb`.
