# <div align='center'>Baileys - Typescript/Javascript WhatsApp Or Telegram Web API XuRzzOffc</div>

<p align="center">
  <img src="https://files.catbox.moe/i497x5.jpg" width="180" alt="XuRzzOffc"/>
</p>

<div align='center'>

![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/whiskeysockets/baileys/total)
![NPM Downloads](https://img.shields.io/npm/dw/%40whiskeysockets%2Fbaileys?label=npm&color=%23CB3837)
![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/whiskeysockets/baileys)
![GitHub License](https://img.shields.io/github/license/whiskeysockets/baileys)
![Discord](https://img.shields.io/discord/725839806084546610?label=discord&color=%235865F2)
![GitHub Repo stars](https://img.shields.io/github/stars/whiskeysockets/baileys)
![GitHub forks](https://img.shields.io/github/forks/whiskeysockets/baileys)

</div>

<div align="center">

# @XuRzzOffc/XuRzzBaileys

A WebSocket-based library for interacting with WhatsApp Web — a fork of
[Baileys](https://github.com/WhiskeySockets/Baileys) with additional socket layers
(Communities, Interop, Privacy, GraphQL) and helpers for special message types
such as payments, products, albums, events, poll results, and order messages.

</div>

---

> **Not affiliated with or endorsed by WhatsApp or Meta.** Using this library may violate
> WhatsApp's Terms of Service and can get your number banned. Use it at your own risk.
> Do not use it for spam, bulk/automated messaging, or stalkerware.

## Table of Contents

- [Why This Library](#why-this-library)
- [Requirements](#requirements)
- [Installation](#installation)
- [Import](#import)
- [Connecting](#connecting)
- [Store](#store)
- [Sending Messages](#sending-messages)
- [Special Message Types](#special-message-types)
- [Events](#events)
- [Merged Features (1.1.0)](#merged-features-110)
- [Private Chat vs Group](#private-chat-vs-group)
- [Examples](#examples)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [Liability](#liability)
- [Credits and License](#credits-and-license)

## Why This Library

- Talks to WhatsApp Web directly over a **WebSocket**; no Selenium or Chromium needed.
- Skipping a browser saves roughly half a gigabyte of RAM.
- Supports the multi-device and web versions of WhatsApp.
- Adds Communities, Interop, Privacy and GraphQL layers plus helpers for payments, products, albums, events, poll results and order messages.

## Requirements

- Node.js **>= 20**
- Optional peer dependencies:
  - `sharp` or `jimp` for image processing
  - `link-preview-js` for link previews
  - `audio-decode` for audio waveforms
  - `ffmpeg` in `PATH` for sticker conversion

## Installation

Install from GitHub under the original package name, so existing imports keep working:

```json
{
  "dependencies": {
    "@whiskeysockets/baileys": "github:XuRzzOffc/XuRzzBails"
  }
}
```

```bash
npm install
```

### Other Install Options

```bash
# From the npm registry (once published)
npm install @XuRzzOffc/baileys

# Directly from GitHub
npm install github:XuRzzOffc/XuRzzBails

# Pin a branch or commit
npm install github:XuRzzOffc/XuRzzBails#main
```

If you install under another package name, use that name in your imports.

## Import

The package is ESM-only.

```js
import makeWASocket, { Browsers, DisconnectReason } from '@whiskeysockets/baileys'
```

CommonJS `require()` works only on Node.js 20.19+ or 22.12+:

```js
const { default: makeWASocket } = require('@whiskeysockets/baileys')
```

## Connecting

### QR Code

`printQRInTerminal` is deprecated. The QR string arrives through `connection.update`.

```js
import makeWASocket, { Browsers, useMultiFileAuthState } from '@whiskeysockets/baileys'

const { state, saveCreds } = await useMultiFileAuthState('auth_info')

const client = makeWASocket({
  browser: Browsers.ubuntu('Chrome'), // or Browsers.XuRzzOffc('Chrome')
  auth: state
})

client.ev.on('creds.update', saveCreds)
client.ev.on('connection.update', ({ connection, qr }) => {
  if (qr) console.log('Scan this QR string:', qr)
  if (connection === 'open') console.log('Connected')
})
```

### Pairing Code

```js
import makeWASocket, {
  Browsers,
  fetchLatestWaWebVersion,
  useMultiFileAuthState
} from '@whiskeysockets/baileys'

const { state, saveCreds } = await useMultiFileAuthState('auth_info')
const { version } = await fetchLatestWaWebVersion()

const client = makeWASocket({
  browser: Browsers.ubuntu('Chrome'),
  version,
  auth: state,
  aiLabel: false // true shows an AI label on bot messages
})

client.ev.on('creds.update', saveCreds)

if (!client.authState?.creds?.registered) {
  const number = '628XXXXXXXXXX' // international format, without '+'
  const code = await client.requestPairingCode(number)
  // custom 8-character code: client.requestPairingCode(number, 'YYYYYYYY')
  console.log('Pairing code:', code)
}
```

## Store

`makeInMemoryStore` caches chats, contacts and messages.

```js
import makeWASocket, { makeInMemoryStore } from '@whiskeysockets/baileys'
import pino from 'pino'

const store = makeInMemoryStore({
  logger: pino().child({ level: 'silent', stream: 'store' })
})

const client = makeWASocket({ /* options */ })
store.bind(client.ev)

client.ev.on('contacts.upsert', () => {
  console.log('Contacts:', Object.values(store.contacts))
})

// Persist to a JSON file, auto-saving every 10 seconds
const stopAutoSave = store.writeToFileInterval('./store.json')
process.on('SIGINT', () => {
  stopAutoSave()
  process.exit(0)
})
```

You can also call `store.readFromFile(path)` and `store.writeToFile(path)`.
For Redis and similar, use `makeCacheManagerStore` (see [API Reference](docs/API.md#store-libstore)).

## Sending Messages

### Send and Relay

```js
// Standard way
await client.sendMessage(jid, { text: 'Hello' })

// Raw message object, bypassing the sendMessage pipeline
await client.relayMessage(jid, { conversation: 'Hello' }, {})
```

### `noSelfSync`

Private chats only. It controls syncing to your own linked devices and does not affect delivery.

- `false` (default): the message is also synced to your other devices.
- `true`: the message is sent to the recipient only.

```js
await client.sendMessage(jid, { text: 'Hello' }, { noSelfSync: true })
await client.relayMessage(jid, { conversation: 'Hello' }, { noSelfSync: true })
```

### Simple Senders

```js
await client.sendText(jid, 'Hi!', { contextInfo: { mentionedJid: [jid] } })
await client.sendImage(jid, { url: './photo.jpg' }, 'Caption')
await client.sendVideo(jid, { url: './clip.mp4' }, 'Caption')
await client.sendAudio(jid, { url: './audio.mp3' })
await client.sendLocation(jid, 'Location name', -6.2, 106.8, 'https://maps.example', '1234567890')
await client.sendPoll(jid, 'Pick one', ['1', '2', '3'], true) // multiSelect
await client.sendQuiz(jid, 'Correct answer?', ['1', '2', '3'], '2') // correct answer
await client.statusMention(jid, { extendedTextMessage: { text: 'Mentioned in status' } })
```

### Quoted Status Style

The simple senders accept an extra argument used as the quoted message.

```js
const quoted = {
  key: { remoteJid: 'status@broadcast', participant: m.sender, fromMe: true },
  message: { conversation: '\0' }
}
const options = { contextInfo: { mentionedJid: [m.sender] } }

await client.sendText(m.chat, 'Hello!', options, quoted)
await client.sendImage(m.chat, { url: './photo.jpg' }, 'Caption', options, quoted)
await client.sendVideo(m.chat, { url: './video.mp4' }, 'Caption', options, quoted)
await client.sendAudio(m.chat, { url: './audio.mp3' }, options, quoted)
await client.sendLocation(m.chat, 'Caption', -6.2, 106.8, 'https://example.com', '1234567890', options, quoted)
await client.sendPoll(m.chat, 'Pick one', ['1', '2', '3'], true, options, quoted)
await client.sendQuiz(m.chat, 'Question', ['1', '2', '3'], '2', options, quoted)
```

## Special Message Types

Handled by `Socket/luxu.js` and invoked automatically by `sendMessage` or `relayMessage`.

### Rich Menu

```js
await client.richMenu(jid, {
  header: { title: 'Menu', image: { url: 'https://example.com/banner.png' } },
  body: { title: 'Choose an option', buttons: ['Profile', 'Help'] },
  footer: { text: 'Open website', url: 'https://example.com' }
})
```

### Product

```js
await client.relayMessage(jid, {
  productMessage: {
    title: 'Product Name',
    description: 'Product description',
    thumbnail: { url: './product.jpg' },
    productId: 'PRODUCT_ID',
    retailerId: 'RETAILER_ID',
    url: 'https://store.example/product',
    body: 'Body text',
    footer: 'Footer text',
    priceAmount1000: 72502, // price x 1000
    currencyCode: 'IDR',
    buttons: [{
      name: 'cta_url',
      buttonParamsJson: JSON.stringify({ display_text: 'Visit', url: 'https://example.com' })
    }]
  }
}, {})
```

### Order

```js
import fs from 'fs'

await client.sendMessage(jid, {
  thumbnail: fs.readFileSync('./thumb.jpg'),
  message: 'Order details',
  orderTitle: 'Store Name',
  totalAmount1000: 72502,
  totalCurrencyCode: 'IDR'
}, { quoted: m })
```

### Poll Result

```js
await client.sendMessage(jid, {
  pollResultMessage: {
    name: 'Poll Title',
    options: [{ optionName: 'Option 1' }, { optionName: 'Option 2' }],
    newsletter: {
      newsletterName: 'Newsletter Name',
      newsletterJid: '1234567890@newsletter'
    }
  }
})
```

### Interactive Buttons

`title` is required when sending media.

```js
await client.sendMessage(jid, {
  image: { url: './banner.jpg' },
  text: 'Message body',
  title: 'Title',
  footer: 'Footer',
  interactiveButtons: [{
    name: 'cta_url',
    buttonParamsJson: JSON.stringify({ display_text: 'Visit', url: 'https://example.com' })
  }]
})
```

A `single_select` button and `messageParams` (for example `bottom_sheet`) are also supported.

### Single Select with Bottom Sheet

```js
await client.sendMessage(jid, {
  image: { url: './banner.jpg' },
  text: 'Body',
  title: 'Title',
  footer: 'Footer',
  interactiveButtons: [{
    name: 'single_select',
    buttonParamsJson: JSON.stringify({ title: '\0' })
  }],
  messageParams: JSON.stringify({
    bottom_sheet: { /* other params */ }
  })
})
```

> Fields such as `sender` and `participant: true` in the options of `sendMessage` or
> `relayMessage` provide group-participant context. See the [API Reference](docs/API.md).

### Member Label and Member Broadcast

```js
await client.sendMessage(jid, { groupLabel: { labelText: 'Admin' } })

await client.sendMessageMembers(jid, {
  extendedTextMessage: { text: 'Announcement' }
}, {})
```

## Events

```js
client.ev.on('connection.update', ({ connection, lastDisconnect }) => {
  console.log('Status:', connection)
})

client.ev.on('messages.upsert', ({ messages }) => {
  for (const m of messages) console.log(m.message)
})

client.ev.on('creds.update', saveCreds)
```

All events are listed in `lib/Types/Events.js`.

## Merged Features (1.1.0)

Version 1.1.0 merges the `wbails` fork layers on top of the XuRzzOffc core:

- Privacy, interop, GraphQL/Wamo and message-builder layers (`lib/Socket/`)
- Extra USync protocols: business, picture, text status, sidelist, feature (`lib/WAUSync/`)
- Sticker pack messages (`{ stickerPacks: {...} }`) and metadata helpers (`lib/Utils/sticker.js`)
- `useSqliteAuthState` (needs Node 22.5+, loaded only when called)
- Store persistence helpers
- 1:1 `cstoken` fallback for private sends without `tctoken`; disable with `{ cstoken: false }`
- Newsletter implementation from WaBail (`lib/Socket/newsletter.js`)

## Private Chat vs Group

- Reply to `msg.key.remoteJid` as is. In private chats it may be `@lid`; the phone-number form is `msg.key.remoteJidAlt`.
- In groups the sender is `msg.key.participant` (alternative: `msg.key.participantAlt`).
- If no recipient device can be resolved, `relayMessage` throws `421`.

## Examples

- [QR login with reconnection](examples/qr-login.js)
- [Pairing code login](examples/pairing-code.js)
- [In-memory store](examples/store-usage.js)

## Known Limitations

- No `.d.ts` files for `lib/`; only `WAProto` ships TypeScript definitions.
- An ASCII banner and promotional link are printed on every import.
- `optionHash` for per-option image polls is not implemented.
- See the [API Reference](docs/API.md) for more notes.

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), then run:

```bash
npm run lint
npm test
```

## Liability

This library began as a project for CS-2362 at Ashoka University. The maintainers of
Baileys cannot be held liable for misuse, as stated in the MIT license, and do not condone
any use that violates WhatsApp's Terms of Service.

## Credits and License

Fork of [Baileys](https://github.com/WhiskeySockets/Baileys), originally created by
[Adhiraj Singh](https://github.com/adiwajshing) and maintained by the WhiskeySockets community.
Thanks to [@pokearaujo](https://github.com/pokearaujo/multidevice) for notes on WhatsApp Multi-Device,
[@Sigalor](https://github.com/sigalor/whatsapp-web-reveng) for notes on WhatsApp Web, and
[@Rhymen](https://github.com/Rhymen/go-whatsapp/) for the Go implementation.

Released under the MIT license; see [LICENSE](LICENSE) for the full text and copyright notices.
