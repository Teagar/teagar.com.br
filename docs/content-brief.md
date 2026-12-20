# Content brief — teagar.com.br

## Audience

1. **Primary — small and mid-sized businesses** (Feira de Santana, BA first, then across Brazil, served remotely) with manual processes, spreadsheets and disconnected tools. They buy outcomes, not stacks.
2. **Secondary — technical buyers and partners** (CTOs, agencies, recruiters) who want proof of engineering depth.

## Value proposition

> Custom software, integrations and automation built to survive production.

Copy line, not a visual rule: the visual identity is defined separately in `docs/visual-identity.md`. Every delivery has scope, acceptance criteria and evidence — the same contract model used by Gartrol.

## Page order and intent

| Section | Job |
|---|---|
| Hero | Who, what, for whom; one primary CTA to contact. Verifiable stats only. |
| Services | Six Teagar Company offers taken from the public org profile, plus applied AI (backed by Gartrol, MCP work). |
| Work | Proof. Three featured (two in-house products + one SaaS), then smaller open-source items grouped to avoid noise. |
| Process | De-risk the purchase: diagnosis → proposal → build → operate. |
| About | Person behind the company: founder, engineer, teacher. |
| Stack | Scannable keywords for technical buyers and SEO. |
| Contact | Low-friction mailto composer; no backend, nothing stored. |

## Sources

- github.com/Teagar profile and public repositories (descriptions, READMEs, Pages URLs).
- github.com/teagarcompany org profile (services, location, contato@teagar.com.br).
- GitHub GraphQL: 2,227 contributions in the last 12 months; 105 public repositories (2026-11-09).
- LinkedIn could not be read (blocked for automated access); no job history was invented.

- github.com/noctalia-dev/community-plugins merged pull requests (#484, #859, #842, #845, #873; Aug-Sep 2026) and plugin directories (languages verified: Luau, with a Node.js .mjs collector for OmniRoute Quota).

## Curation decisions

- **Open-source contributions block:** only merged PRs in the third-party Noctalia community-plugins repository. Excluded: a trivial README PR, a private org repository, and an open unmerged PR.

- **Excluded:** Coalito (handles third-party financial/contract data), MeliGPT client (unofficial integration with a third-party service), private research repos, Tenkaichi3Decomp (decompilation of a commercial game — legal/reputational risk on a client-facing page), class-session repos.
- **Private products** (Gartrol, Teagarden) are described by capability only, with no repository links or internal URLs.
- No claims about employers, clients, years of experience or response times that could not be verified.
- Stats are rounded down (100+, 2,200+).

## Voice

Direct, specific, first person singular for Thiago, company name for offers. No hype words, no emojis. pt-BR is the source language; en is a native rewrite, not a literal translation.

## Results (owner statement, 2026-11-10)

The results section reports only what the owner stated, without client names:

- +150% production at a multinational e-commerce company.
- Customer service automations that sped up the team's work, raising productivity and improving service quality and quality of life.
- A very serious LGPD incident prevented at a multinational: a flaw that could have leaked the personal data of every registered user.
- Company focus: improve each person's working conditions and grow the business by applying real solutions.

Do not add figures, methods or client details that the owner has not provided.

## Local focus: Feira de Santana (owner decision, 2026-11-10)

- The site names the city again: "Feira de Santana, BA · atendimento em todo o Brasil". The street address stays hidden (Google Business Profile shows a service area); never publish it.
- `/feira-de-santana/` (pt-BR only) is the local landing page. Its local cases are the only ones the owner confirmed for the city: the customer service (SAC) automation and Gartrol (built to improve the management of developers).
- The SAC case is TNF-e (owner statement, 2026-11-10): it extracted the data from invoice (NF) PDFs of more than 200 carriers, turned it into usable data and built the direct tracking link for each package. Do not name the employer or add figures beyond these.
- The testimonial is a lightly edited excerpt of a Gartrol user's voice message ("gastrô"/"carros" in the raw transcription are Gartrol/cards). It stays anonymous unless the user agrees to be named.

## About section voice (owner request, 2026-11-10)

- The owner found the old About generic and AI-sounding. It now uses a first-person voice built only on facts already on the site: the Thiago/Teagar pair (same idea as the navbar roll), TNF-e, Gartrol and the 21-module teaching track. Avoid slogans, rule-of-three lists, aphorisms and em dashes in this section.
- "Agora" / "Now" is a dated now-page block (Derek Sivers' /now idea). Keep it short and factual, and update the date and items when the work changes.

## Customer service time per case (owner statement, 2026-11-10)

- At one of the multinationals the owner worked with, the average time per customer service case went from 7–15 minutes to 3–6 minutes after his solutions, with better quality of life and service quality. Shown on the support result card as "3–6 min" with a before/after range chart.
- Publish the ranges as given; do not turn them into a single average or percentage, and do not name the company.


## SESILITA (Hackathon+ SESI Saúde 2026)

Declaração do dono: 2º lugar no Hackathon+ SESI Saúde 2026 (15/11/2026), projeto no ar em https://sesilita.teagar.com.br. Equipe de cinco (créditos no README do repositório); pelo histórico de commits, o dono fez o leitor de documentos (base: Teagar/SECILITA_PLANILHAS) e o deploy. Publicar sempre com "Dados fictícios" e sem números de clientes ou de pacientes. O campo `award` de um item de projeto vira a faixa laranja do card e entra no JSON-LD da Person como `award`.

## Pagamento de protestos (cliente, dezembro de 2026)

Projeto para um cliente de recuperação de crédito, em homologação. Publicar sempre anônimo, como os casos de Resultados: sem o nome do cliente, da plataforma de protesto, da processadora de cartão, dos credores ou de órgãos públicos, e sem links (o código e os ambientes são privados). Há teste que falha se algum desses nomes aparecer no build. Só fatos conferidos no repositório: cartão no formulário da processadora, regras contra cobrança dupla, conciliação a cada minuto, baixa automática na plataforma de protesto, conversor de planilhas e proposta de API para negativação. Sem números de resultado até estar em produção; volume esperado não é resultado. Se o cliente autorizar o nome, trocar a categoria e o texto juntos nas duas línguas.

## Prospectus (produto Teagar, beta)

Ferramenta de prospecção B2B pelo WhatsApp (teagarcompany/prospectus, privado), em teste com os primeiros clientes desde dezembro de 2026. Descrever como "envio um a um, por clique, com o vendedor no controle", nunca como automação ou disparo de WhatsApp. Sem nomes de clientes ou de contas de teste e sem números de uso (leads, mensagens) até haver uso estável. Conta como produto próprio no número do topo (4: Gartrol no ar; Teagarden e Prospectus em beta; Egogero em desenvolvimento).
