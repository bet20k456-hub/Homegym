# HomeGym — como colocar no ar na Vercel (grátis)

Oi, José! Este pacote é o HomeGym completo para publicar: contas, perfil,
plano de treino com dias livres e vídeos, ofensiva, comunidade com pedidos
de amizade, chat flutuante, notificações e Premium de **R$ 14,90/mês** pago
no Pix pelo Mercado Pago, liberando sozinho depois que o pagamento cai.
Quem paga vê o Mercado Pago — **nunca o seu Pix pessoal**.

> ⚠️ **Nunca mande senha nem token no chat** (nem para mim). Token só é
> colado dentro dos sites oficiais: Vercel e Mercado Pago.

Você vai precisar de 3 contas gratuitas, todas no seu e-mail:
1. **Vercel** (você já criou, só com e-mail) — onde o site fica no ar.
2. **Neon** (banco de dados grátis) — onde ficam as contas das pessoas.
3. **Mercado Pago Developers** — você já criou a aplicação “HomeGym” e já
   pegou o Access Token uma vez; vai usar o mesmo token aqui.

---

## Passo 1 — Criar o banco grátis (Neon)

1. Entre em **neon.tech** e toque em **Sign up**.
2. Cadastre com o seu e-mail (o mesmo da Vercel, se puder) e confirme o
   e-mail se ele pedir.
3. Crie um projeto chamado **homegym** (pode deixar as opções como estão).
4. Na tela do projeto, procure **Connection string** (ou “Connect”).
5. Copie a linha que começa com `postgresql://...` — essa é a sua
   **DATABASE_URL**. Guarde só para você, não mande para ninguém.

## Passo 2 — Subir o HomeGym na Vercel

1. Descompacte o arquivo **homegym.zip** no celular/computador.
2. Entre em **vercel.com**, faça login com seu e-mail.
3. Toque em **Add New… → Project**.
4. Se aparecer opção de importar do GitHub e você **não** tem GitHub, use a
   opção de **arrastar/soltar a pasta** (“Deploy” por upload), se ela
   aparecer na sua tela. Se não aparecer upload, o caminho gratuito é criar
   uma conta grátis no **github.com**, criar um repositório chamado
   `homegym`, enviar os arquivos desta pasta para ele (botão
   **Add file → Upload files**) e depois, na Vercel, importar esse
   repositório em **Add New… → Project → Import**.
5. Nome do projeto: **homegym**. Não mude mais nada e toque em **Deploy**.
6. Espere terminar. A Vercel mostra um endereço tipo
   `homegym-xxxx.vercel.app` — esse é o link público do seu app. 🎉

## Passo 3 — Configurar as variáveis (segredos) na Vercel

Sem isso o app abre, mas login e pagamento não funcionam.

1. Na Vercel, abra o projeto **homegym**.
2. Vá em **Settings → Environment Variables**.
3. Adicione uma por uma (nome à esquerda, valor à direita) e salve:

   | Nome | Valor |
   |---|---|
   | `DATABASE_URL` | a linha `postgresql://...` que você copiou do Neon |
   | `MP_ACCESS_TOKEN` | seu Access Token de **produção** do Mercado Pago (começa com `APP_USR-`) |
   | `OWNER_EMAIL` | o seu e-mail (o mesmo que você vai usar para criar sua conta no HomeGym) |
   | `APP_SECRET` | invente uma frase longa e aleatória, ex.: `homegym-jose-2026-uma-frase-bem-longa-123` |

4. Depois de salvar as 4, vá em **Deployments**, toque nos três pontinhos
   do último deploy e em **Redeploy** (publicar de novo), para as variáveis
   valerem.

### Onde pegar o MP_ACCESS_TOKEN de novo (se precisar)

1. Entre em **mercadopago.com.br/developers** com sua conta.
2. Abra a aplicação **HomeGym** que você já criou.
3. Vá em **Credenciais de produção** e copie o **Access Token**
   (começa com `APP_USR-`). Cole **só na Vercel**, nunca no chat.

## Passo 4 — Criar sua conta de dono no site novo

1. Abra o link do HomeGym (o `...vercel.app`) no Chrome.
2. Toque em **Criar conta**, coloque seu nome, **o mesmo e-mail que você
   colocou em `OWNER_EMAIL`** e invente uma senha.
3. Pronto: você entra como **👑 DONO**, com **Premium automático** (sem
   pagar), selo ★ PRO e o botão **👑 Dono** no topo.
4. No Painel do dono você vê quantas contas existem, quantos Premium e
   quanto já entrou, e pode liberar Premium manual de cortesia pelo e-mail
   da pessoa.

> Atenção: a conta que você criou no HomeGym aqui dentro do Muse **não**
> vem junto — no site novo você cria a conta de novo (mesmo e-mail, senha
> nova que você escolher).

## Passo 5 — Testar o pagamento

1. Peça para alguém de confiança criar conta no link e assinar o Premium
   (ou crie uma segunda conta sua com outro e-mail para testar).
2. A pessoa escaneia o QR Code Pix de R$ 14,90 e paga.
3. Ela toca em **“Já paguei, conferir”** — o Premium libera sozinho e o
   dinheiro cai na sua conta do Mercado Pago (menos a taxinha deles, uns
   centavos).
4. Você recebe notificação no sininho 🔔 quando alguém assina.

## Passo 6 — Divulgar

Texto pronto para WhatsApp:

> Fala, pessoal! Montei um app gratuito de treino em casa 💪 Você escolhe
> seu objetivo, os dias que quer treinar e ele monta seu plano da semana,
> com vídeo mostrando como fazer cada exercício. Testa aí e me conta o que
> achou: [cole seu link aqui]

Instagram (legenda/story):

> Treinar em casa sem saber por onde começar? Criei o HomeGym: plano da
> semana do seu jeito, dias livres e vídeo de cada exercício. Link na bio 💪🔥

---

## O que tem dentro deste pacote

- `index.html` — a tela do app (treinos, perfil, comunidade, chat,
  notificações, Premium, anúncios só no grátis, botão de baixar discreto
  no começo e no fim da página).
- `api/index.js` — o servidor (funções serverless da Vercel): cadastro,
  login, perfil, plano, ofensiva/histórico, amizades com aceitar/recusar,
  chat, notificações, checkout Pix do Mercado Pago e painel do dono.
  As tabelas do banco são criadas sozinhas na primeira vez que alguém usa.
- `package.json` / `vercel.json` — configuração para a Vercel publicar.
- `manifest.json` — permite “Adicionar à tela inicial” como aplicativo.
- `.env.example` — só os **nomes** das variáveis (sem valores reais).

## Limitações honestas (para você saber)

- **Anúncios são de exemplo** (um espaço marcado “Anúncio”). Anúncio de
  verdade, que paga, precisa ligar uma rede de anúncios depois, com o site
  já no ar e com visitas.
- **Foto de perfil própria** não é guardada nesta versão pública (para não
  armazenar imagem pessoal no servidor); o perfil usa bonequinhos, cores e
  formas — as formas exclusivas e temas são Premium.
- **Vídeos** abrem a busca do YouTube de “como fazer” cada exercício.
- **Premium é 30 dias por pagamento Pix** (a pessoa paga de novo para
  renovar). Cobrança automática todo mês no cartão é uma etapa futura.
- Planos gratuitos da Vercel/Neon têm limites; se o app crescer muito,
  pode precisar de plano pago (aí já deve estar entrando dinheiro).
- Se travar em alguma tela, me chama e me fala **o que apareceu na tela**
  (sem mandar senha/token) que eu te guio daí.
