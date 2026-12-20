# Moeda Bússola · Bitcoin Cash for Mozambique

An independent, plain-language guide to **Bitcoin Cash (BCH)** for readers in Mozambique. It runs from the origins of Bitcoin to modern BCH: CashTokens, post-quantum vaults and more.

Built by **alberdioni8406** under the CashCompass brand.

> **This is version 1.** It is a first release, and more features and content are on the way. Expect rough edges, and please tell us what to fix.

---

## What is this project?

Many people in Mozambique already use digital money every day. This site explains, in simple language and in three languages, what Bitcoin Cash is, how it works, and how to start using it safely.

It is meant for newcomers, shop owners, students and community organisers. No technical background is needed.

## What is inside

- **The basics:** what BCH is, how a payment works (with an illustrated diagram), and why it matters.
- **A story in dates:** from the 2008 white paper to the 2017 launch of BCH and what came after.
- **CashTokens:** custom tokens on BCH, explained with a fishing-cooperative example.
- **Post-quantum vaults:** a plain-language look at how the network is preparing for the future.
- **BCH in Mozambique:** commerce, remittances and community, plus a fee simulator.
- **Safe start:** wallet links (Selene, Paytaca, Cashonize, Electron Cash, Bitcoin.com Wallet), links to official sites, and security basics.
- **Three languages:** Português, Xichangana and English, switchable from the top bar.
- **Listen mode:** chapters read aloud using the phone's own voice.
- **Merchant map and list:** Maputo and Matola.
- **Printable shop poster:** type a business name and a BCH address to get a QR poster.
- **Data-light mode:** the "Lite" button removes fonts, illustrations and animation to save mobile data.
- **Original artwork:** the logo (a baobab inside a sun-compass coin) and all illustrations are original SVG.

## Run it locally

It is one static file with no build step.

1. Open `index.html` in a browser.
2. Or serve the folder: `npx serve .`

## Deploy on Vercel

1. Push this repository to GitHub.
2. In Vercel choose **Add New → Project** and import the repo.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy.

## Customise

| What | Where in `index.html` |
| --- | --- |
| Donation address | the `ADDR` constant in the script, and the `<code id="addr">` in the footer |
| Merchants on the map list | the `MERCHANTS` array in the script |
| Translations | the `T` object (English `en` and Xichangana `ts`, matched by position) and the `K` object (named keys) |
| Colours | CSS variables at the top of the `<style>` block |

## Roadmap

Ideas for future versions:

- Native-speaker review and polish of the Xichangana text
- A recorded Changana voice, since device voices read it with a Portuguese accent
- A merchants file that non-developers can edit
- A "How to buy your first BCH safely" guide
- A glossary in all three languages
- A short version for sharing on WhatsApp
- More lessons for merchants

## Contributing

Suggestions, corrections and translations are welcome. Open an issue or a pull request, or reach out on X: [@alberdioni8406_](https://x.com/alberdioni8406_).

Native Xichangana and Portuguese speakers are especially welcome to review the text.

## Important notes

- **This is education, not financial advice.** The price of BCH goes up and down a lot. Only use money you can afford to risk.
- **Check the facts.** Dates and technical details should be verified against official sources. The network keeps changing.
- **Check the law.** The rules for cryptocurrencies in Mozambique can change. Look at the current guidance from the Bank of Mozambique.
- **Check the links.** Always confirm that a wallet download link is official before installing.

## License

The **text** of this guide is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share, translate and adapt it, including commercially, as long as you credit **alberdioni8406 (CashCompass)**, link to the license and say if you made changes. See the [LICENSE](LICENSE) file.

The source code, logo and illustrations are **not licensed for reuse yet**. Please get in touch before reusing them.

## Support the project

Donations in BCH keep this work going:

```
bitcoincash:qzc70w42qa75zyd5r3zauttaszunxv274qlnvq9040
```

---

## Resumo em português

**Moeda Bússola** é um guia independente e em linguagem simples sobre Bitcoin Cash para leitores de Moçambique, disponível em português, xichangana e inglês. Explica o que é o BCH, como funciona, a sua história, os CashTokens e os cofres pós-quânticos. Também tem carteiras recomendadas, um mapa de comerciantes, cartazes para imprimir, leitura em voz alta e um modo leve para poupar dados.

**Esta é a primeira versão.** Mais funcionalidades e conteúdos virão. Sugestões e correções são bem-vindas. O conteúdo é educativo e não constitui aconselhamento financeiro.
