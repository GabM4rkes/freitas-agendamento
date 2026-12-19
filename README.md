# Freitas Barber Shop — Sistema de Agendamento

Página de agendamento + painel do dono para a Freitas Barber Shop
(Av. Brasil, 275 — São Sebastião do Paraíso/MG · @freitasbarbers).

**Como funciona**
- Cliente escolhe serviço → dia → horário (só horários livres aparecem) → nome/WhatsApp.
- O pedido fica **pendente** e reserva o horário por **2 horas**.
- O dono entra em `/painel`, confirma ou recusa. **Confirmado bloqueia o horário pra todo mundo; recusado libera na hora.**
- Cliente acompanha o status pelo código de 6 caracteres.
- Painel tem botão de WhatsApp com mensagem pronta pra avisar o cliente.

**Stack:** Node.js + Express, frontend HTML/CSS/JS puro, banco em arquivo JSON
(`data/db.json`) com escrita atômica. Sem build, sem framework.

> ⚠️ **Preços são exemplos** (Corte R$35, Barba R$25, Corte+Barba R$55,
> Pigmentação R$20, Sobrancelha R$15). Ajuste em `SERVICES` no `server.js`
> com os valores reais antes de divulgar.

## Rodar localmente

```bash
npm install
OWNER_PIN=um-pin-secreto npm start
# abre http://localhost:3000  (painel em /painel)
```

## Variáveis de ambiente

| Variável | Pra quê |
|---|---|
| `PORT` | Porta do servidor (a hospedagem define sozinha) |
| `OWNER_PIN` | PIN do painel do dono. **Obrigatório em produção** — sem ele o padrão é `1234` (só pra demonstração). |

## Deploy (grátis)

Use **Render** ou **Railway** — são os que rodam um servidor Node persistente.
**Vercel não serve** pra este projeto: ela é feita pra funções serverless e
páginas estáticas; um Express com arquivo JSON local não persiste lá.

### Render (recomendado)
1. Suba esta pasta pra um repositório no GitHub.
2. Em [render.com](https://render.com) → **New → Web Service** → conecte o repositório.
3. Build command: `npm install` · Start command: `npm start`.
4. Em **Environment**, adicione `OWNER_PIN` com um PIN secreto (só o dono sabe).
5. Deploy. O endereço fica tipo `https://freitas-agendamento.onrender.com` — é esse link que vai pro cliente e pra bio do Instagram.

### Railway
1. Em [railway.app](https://railway.app) → **New Project → Deploy from GitHub repo**.
2. Adicione a variável `OWNER_PIN`. O start é detectado pelo `package.json`.

## ⚠️ Limitação importante: disco efêmero

Nos planos grátis do Render/Railway o disco é **efêmero**: a cada deploy ou
reinício do servidor, o `data/db.json` volta ao estado do repositório — ou
seja, **os agendamentos somem**. Pra demonstração e pros primeiros dias tá
ok, mas antes de depender disso no dia a dia, escolha uma destas saídas:

1. **Disco persistente** (Render cobra ~US$ 7/mês pelo plano com disco; Railway tem volumes pagos) — mantém o JSON e nada muda no código.
2. **Migrar pra Postgres/Supabase** (grátis no Supabase): criar uma tabela
   `appointments` com as mesmas colunas do JSON e trocar as funções
   `save()`/leitura do `server.js` por queries. É a solução definitiva e
   também permite rodar mais de um servidor ao mesmo tempo.

Enquanto estiver no JSON: **um servidor só** (processo único). Não escale
pra múltiplas instâncias, senão cada uma tem seu próprio arquivo.

## Estrutura

```
server.js          API REST + regras de agendamento
public/index.html  página pública
public/app.js      fluxo de agendamento do cliente
public/painel.html painel do dono (/painel)
public/painel.js   confirmar/recusar, agenda, histórico
public/styles.css  visual escuro/dourado
data/db.json       banco (criado automaticamente, fora do git)
```

## API

| Rota | Descrição |
|---|---|
| `GET /api/info` | dados da loja, serviços, status aberto/fechado |
| `GET /api/slots?date=AAAA-MM-DD` | horários do dia e disponibilidade |
| `POST /api/appointments` | criar pedido `{serviceId,date,time,name,phone}` |
| `GET /api/appointments/:code` | status do pedido pelo código |
| `POST /api/owner/login` | `{pin}` → token do painel |
| `GET /api/owner/appointments` | lista completa (header `x-owner-token`) |
| `POST /api/owner/appointments/:id/decide` | `{decision: confirmed\|rejected\|cancelled}` |
