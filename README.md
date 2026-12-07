# 📦 Bot do Almoxarifado: do WhatsApp para a impressora térmica

A equipe pede material num grupo do WhatsApp. O bot lê a mensagem, entende o pedido e imprime um ticket na impressora térmica do almoxarifado. O almoxarife separa o material pelo papel, sem precisar rolar a conversa atrás do que foi pedido.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![whatsapp-web.js](https://img.shields.io/badge/whatsapp--web.js-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![ESC/POS](https://img.shields.io/badge/impressora-ESC%2FPOS_USB-555?style=flat-square)
![Windows](https://img.shields.io/badge/roda_em-Windows-0078D4?style=flat-square)

## Como funciona

```
Grupo do WhatsApp ──► index.js ──► parser.js ──► fila de impressão ──► printer.js ──► térmica USB
                       (filtra grupo     (lê responsável,     (um pedido       (monta o
                        e palavra-chave)  encanador e itens)   por vez)         ticket)
```

- Só olha o grupo configurado em `NOME_DO_GRUPO` e só mensagens com a palavra-chave (`PALAVRA_CHAVE`, padrão `pedido`).
- Se o formato estiver errado, responde no próprio grupo com o modelo certo.
- Fila de impressão: se dois pedidos chegarem juntos, o segundo espera o primeiro terminar, para a impressora USB nunca ser aberta duas vezes.
- A sessão do WhatsApp fica salva (`LocalAuth`): o QR code só é pedido na primeira vez.
- O `INICIAR-BOT.bat` reinicia o bot sozinho em 5 segundos se ele cair (queda de internet, erro etc.).

## Formato do pedido

```
Pedido

Responsável: Carlos

Encanador: João
2 união
5 adaptador com registro
10 metros pead
```

Cada item é uma linha com a quantidade na frente. Linha sem número conta como 1.

## Ticket impresso

```
==============================
   PEDIDO ALMOXARIFADO
==============================

             JOÃO              ← em letra grande
------------------------------
2   UNIÃO
5   ADAPTADOR COM REGISTRO
10  METROS PEAD
------------------------------
Responsavel: CARLOS
07/12/2026 15:30
==============================
```

## Requisitos

- Windows com **Node.js 18 ou mais novo** ([nodejs.org](https://nodejs.org))
- Impressora térmica USB compatível com **ESC/POS**
- Um celular com WhatsApp para conectar como aparelho (de preferência um número só para isso)

> **Driver da impressora:** o `escpos-usb` fala com a impressora via libusb. No Windows, normalmente é preciso trocar o driver dela para **WinUSB** com o [Zadig](https://zadig.akeo.ie/). Depois disso a impressora deixa de aparecer como impressora comum do Windows e passa a ser usada só pelo bot.

## Instalação

```bat
git clone https://github.com/eloycasaglande/almoxarifado-whatsapp-bot.git
cd almoxarifado-whatsapp-bot
npm install
copy .env.example .env
```

Edite o `.env`:

```ini
NOME_DO_GRUPO=CENTRAL DO ALMOXARIFADO
PALAVRA_CHAVE=pedido
```

Teste a impressora:

```bat
node teste_impressora.js
```

Inicie o bot com dois cliques no **`INICIAR-BOT.bat`**. Na primeira vez aparece um QR code: no celular, abra o WhatsApp → **Aparelhos conectados** → **Conectar aparelho** e escaneie.

### Iniciar junto com o Windows

1. Aperte `Windows + R`, digite `shell:startup` e Enter.
2. Cole na pasta que abrir um **atalho** do `INICIAR-BOT.bat`.

### Gerar um executável (opcional)

`criar_executavel.bat` instala o [pkg](https://github.com/vercel/pkg) e gera `dist/almoxarifado.exe`.

## Estrutura

| Arquivo | Função |
|:--|:--|
| `index.js` | Conexão com o WhatsApp, filtro de grupo e palavra-chave, fila de impressão |
| `parser.js` | Interpreta a mensagem (responsável, encanador e itens) |
| `printer.js` | Monta e imprime o ticket |
| `teste_impressora.js` | Imprime uma página de teste |
| `INICIAR-BOT.bat` | Inicia o bot e reinicia se ele cair |
| `criar_executavel.bat` | Gera o `.exe` com o pkg |

## Problemas comuns

| Sintoma | O que fazer |
|:--|:--|
| `Falha na autenticação` | Apague a pasta `.wwebjs_auth` e escaneie o QR de novo |
| `Impressora não encontrada` | Confira o cabo USB e se o driver WinUSB foi instalado pelo Zadig |
| Bot não responde aos pedidos | Confira se `NOME_DO_GRUPO` está idêntico ao nome do grupo (maiúsculas e acentos) |

## Avisos

- A pasta `.wwebjs_auth` dá acesso ao WhatsApp conectado. Ela já está no `.gitignore`: **nunca** versione nem compartilhe.
- O `whatsapp-web.js` não é uma API oficial do WhatsApp. Use um número dedicado ao bot.
