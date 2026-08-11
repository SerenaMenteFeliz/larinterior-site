# larinterior-site — instruções para IA

Landing de captura do **Desafio de 7 Dias** (produto Lar Interior, da Liz), dentro do guarda-chuva
Serena Mente Feliz. HTML estático + uma função serverless na Vercel. **Sem framework, sem build,
sem dependência de runtime** — `package.json` só declara `type: module` e o Node 24.

Contexto de produto, copy e decisões vivem no **Vault Zuppas**
(`C:\Users\Yan\Desktop\Yan\Obsidian\Vault Zuppas`), não aqui. Notas principais:
`20 - Projetos/Lar Interior/`, `30 - Áreas/Tecnologia/Arquitetura - Dados e Tracking.md`,
`70 - IA/credenciais.md`.

## Estrutura

```
desafio-7-dias/index.html   página inteira (HTML + CSS + JS inline)
desafio-7-dias/assets/posthog-init.js
api/subscribe.js            serverless: Supabase (crítico) → Brevo (best-effort) → PostHog
supabase/migrations/        SQL versionado, aplicar à mão no painel do Supabase
vercel.json                 redirect / → /desafio-7-dias
```

## Deploy

GitHub `SerenaMenteFeliz/larinterior-site`, branch **`master`**. Push em `master` = redeploy
automático de produção. Domínio: `larinterior.serenamentefeliz.com` (DNS na Hostgator).

**Código correto no repo não está no ar até publicar.** Antes de afirmar que uma correção está
valendo: `git log origin/master..HEAD` (o que ainda não subiu) e conferir o deploy `Ready` na
Vercel. Já aconteceu de a conclusão ser tirada do arquivo local.

## Env vars (Vercel, Production + Preview)

`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `BREVO_API_KEY`, `BREVO_LIST_ID`, `POSTHOG_API_KEY`.

Duas armadilhas reais, ambas já custaram lead:

1. **Chave revogada não avisa ninguém.** Em 04/08/2026 a `SUPABASE_SERVICE_ROLE_KEY` foi revogada
   e `/api/subscribe` passou a devolver 500 por 3 dias. **23 leads reais perdidos**, sem nenhum
   sinal na tela: o front chama a API em fire-and-forget e mostra a tela de sucesso de qualquer
   jeito. Ao mexer em qualquer coisa de captura, verificar o valor real contra
   `70 - IA/credenciais.md` no vault e testar ao vivo.
2. **BOM em env var quebra `fetch` com erro obscuro.** Colar valor com BOM invisível gera
   `ByteString` inválida. Ver `Conceito - BOM em Env Var Quebra Fetch com Erro Obscuro (ByteString)`
   no vault.

## Convenção de dados (compartilhada com `metodocalice-site` e `serena-app`)

Cada opt-in grava 3 colunas em `lead_events`: `event_type` (estágio de funil), `offer` (a oferta),
`product` (o produto). Aqui o default é `lista-espera` / `desafio-7d` / `lar-interior`.

- **`source` é coluna gerada** (`GENERATED ALWAYS AS ... STORED`, concatena as 3 com `-`). Nunca
  escrever nela, nunca aceitá-la como campo de formulário.
- **A coluna de data em `lead_events` é `signed_at`, não `created_at`** (em `contacts` é
  `created_at`). Query com o nome errado volta vazia sem erro.
- `event_type` é vocabulário fechado de estágio de funil, não de canal. Canal é `utm_content`.
  Antes de inventar um valor novo, perguntar se é estágio novo ou só oferta/canal diferente.

## Ordem de gravação em `api/subscribe.js`

Supabase é o sistema de registro e é **crítico**: se falhar, aborta e responde erro. Brevo e
PostHog são best-effort — falha neles não pode derrubar a captura do lead. Manter essa hierarquia
ao mexer no arquivo.

## `?preview=1`

O painel interno do `zuppas-life` embute esta página ao vivo num iframe usando `?preview=1`, e o
PostHog é suprimido nesse modo pra não sujar as métricas. Não remover nem renomear esse parâmetro
sem ajustar o `zuppas-life` junto.

## Ao mexer aqui

- Editar o HTML direto, sem introduzir build ou framework — a simplicidade é decisão, não acidente.
- Testar abrindo `index.html` no navegador: em `file://` ou `localhost` a serverless não existe e a
  página entra em modo de teste sozinha (mostra sucesso sem enviar nada). Isso **não** valida a
  captura; validação real é lead de verdade em produção mais linha nova no banco.
- **O `README.md` deste repo está desatualizado** (descreve a infra de Vercel/domínio como
  pendente, quando está no ar desde 26/06 e 20/07). Confiar no vault, não nele.
