# Larissa & Jéssica: site do casamento

Convite virtual do casamento de **Larissa Silva Andrade Brito** e **Jéssica Ohana Souto Ferreira**.

- **Cerimônia civil:** 20/01/2027, às 15h30, no Salão do Cartório de Registro Civil (Rua Góes de Calmon, 160, Centro, Vitória da Conquista – BA). Pedimos pontualidade.
- **Recepção:** às 18h00, no Salão de eventos do Condomínio Candeias Flowers (nº 185, Universidade)

O site é uma página só (`index.html`). Não precisa de instalar nada nem de build.

## O que tem no site

- Tela de abertura "Abrir convite", que começa a tocar *Sei*, de Nando Reis (vídeo oficial do YouTube)
- Contagem regressiva até a cerimônia
- Nossa História, em linha do tempo
- Cerimônia e recepção com mapa do Google e botões de rota
- Confirmação de presença (RSVP), com envio da resposta pelo WhatsApp
- Mensagem final com a begônia maculata

## Antes de publicar: WhatsApp das confirmações

Abra o `index.html`, procure a linha abaixo e coloque o número com DDI e DDD, só os números:

```js
const WHATSAPP = "";          // ex.: "5577999998888"
```

Se ficar vazio, o convidado escolhe o contato quando o WhatsApp abrir.

## Subir no GitHub

1. Crie um repositório novo no GitHub (por exemplo, `casamento-larissa-jessica`).
2. Na página do repositório, clique em **Add file → Upload files**, arraste o `index.html` e o `README.md` e clique em **Commit changes**.

Se preferir usar o terminal:

```bash
git init
git add .
git commit -m "Site do casamento"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/casamento-larissa-jessica.git
git push -u origin main
```

## Hospedar no Netlify (pelo GitHub)

1. Entre em app.netlify.com e clique em **Add new site → Import an existing project → GitHub**.
2. Escolha o repositório. Deixe **Build command** vazio e **Publish directory** como `.` (ou vazio).
3. Clique em **Deploy**. O endereço fica em **Site configuration → Change site name** (por exemplo, `larissa-e-jessica.netlify.app`).

A cada `push` no GitHub, o Netlify atualiza o site sozinho.

## Outra opção: GitHub Pages

No repositório, vá em **Settings → Pages**, escolha a branch `main`, pasta `/ (root)`, e salve. O site fica em `https://SEU-USUARIO.github.io/casamento-larissa-jessica/`.

## Observações

- Os navegadores não deixam a música começar sozinha. Ela começa quando o convidado toca em "Abrir convite". No iPhone, às vezes é preciso apertar o play no tocador que aparece no canto.
- Se o YouTube não deixar o vídeo tocar dentro de outros sites, o tocador mostra o link "Ouvir no Spotify". Para trocar o vídeo, altere `const VIDEO = "aWVGIlaohKM";`.
