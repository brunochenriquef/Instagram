# Projeto: religar o app da community

Início: 14/12/2026. Responsável: Bruno (com o Claude). Base: documento do Carlos "Código e automação do app" (08/12/2026).

## O que é

Três peças no mesmo banco (Supabase), com e-mail pelo Resend e hospedagem na Vercel:

1. **App dos membros** (Next.js): login, perfil, diretório, encontros, indicações, placar, boletins, IA e painel de quem conduz.
2. **Site público** (HTML puro): página inicial, candidatura, adesão e guia do app.
3. **Backend da candidatura**: recebe o formulário e manda os e-mails de aprovar/recusar.

## Onde está o código

- Repositório privado `community-app` (a criar pelo Bruno no GitHub; o Claude sobe o código).
- Já feito pelo Claude, em 2 commits: (1) código original recriado do documento (160 arquivos, 33 migrações, sem nenhuma chave);
  (2) menções ao Carlos trocadas por "quem conduz", e-mails assinados como "Equipe community", "Quem conduz" só com o Bruno.

## Decisões

| Data | Decisão |
|---|---|
| 14/12 | E-mails assinam "Equipe community" |
| 14/12 | "Quem conduz" no site: só o Bruno, por enquanto |
| 14/12 | Código em repositório separado do Instagram |

## Passo a passo (11 passos do documento do Carlos, seção 6.5)

| # | Passo | Quem | Status |
|---|---|---|---|
| 0 | Comprar o domínio (registro.br) | Bruno | ⬜ |
| 0 | Criar contas: Supabase, Vercel, Resend | Bruno | ⬜ |
| 1 | Código em pastas e no GitHub | Claude | 🟡 pronto, falta o repositório |
| 2 | Criar o projeto no Supabase | Bruno + Claude | ⬜ |
| 3 | Ligar extensões (pgcrypto, supabase_vault, pg_cron, pg_net) | Bruno + Claude | ⬜ |
| 4 | Rodar as 33 migrações (trocar antes o admin no seed) | Claude guia | ⬜ |
| 5 | Criar o segredo `community_reset_secret` | Claude guia | ⬜ |
| 6 | Pastas de arquivos (boletins, avatares) e regras | Claude guia | ⬜ |
| 7 | Resend: domínio verificado + chave de API | Bruno | ⬜ |
| 8 | Publicar o app na Vercel com as variáveis | Bruno + Claude | ⬜ |
| 9 | Apontar o relógio (pg_cron) para o endereço novo | Claude guia | ⬜ |
| 10 | Primeiro acesso do admin | Bruno | ⬜ |
| 11 | Testar a fila de e-mail com o próprio Bruno | Bruno | ⬜ |
| + | Trazer os membros (`Listas da community.xlsx`) e convidar | Bruno + Claude | ⬜ |
| + | Religar candidatura e site público | Claude | ⬜ |
| + | Agenda do Google e IA (opcionais) | depois | ⬜ |

## Alertas do Carlos

- As 33 migrações nunca rodaram num banco vazio: pode aparecer erro no meio.
- `/api/avisos` pede até 120 s de execução: conferir o limite do plano da Vercel.
- Scripts de boletim foram feitos para Mac (login no app Chaves).
- O modelo de IA está fixado em `src/app/api/ia/route.ts` e `src/app/api/resumo/route.ts` (constante `MODELO`).
- Imagens do site, ícones e o QR antigo ficaram com o Carlos.
