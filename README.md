# Känslor och kompisar

Känslor och kompisar is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kanslor.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kanslor

> Nallen visar glad, ledsen eller rädd. Barnet gissar känslan och väljer sedan en snäll handling: kram, hålla handen eller skratta tillsammans.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## Lgr22

- Samhällskunskap årskurs 1–3, Att leva tillsammans: ”Samtal om och reflektion över moraliska frågor och livsfrågor med betydelse för eleven, till exempel kamratskap, könsroller och döden.” (SH.1-3.1.3)

## About this app

Lek för barn 4–7 år: Nalle visar en känsla med ansikte och kropp, barnet gissar (glad, ledsen, rädd)
och väljer sedan en snäll handling (kram, hålla handen, skratta tillsammans). Sex rundor, fri lek med
ansiktena på slutet.

- Live: https://kanslor.shipholm.dev
- Källa: `spel/kanslor/` i monorepot, publiceras med `bash verktyg/publicera.sh kanslor`
- Skal: `index.html` + `app.js` (allt ritas i canvas), `kotten.js` (maskoten), `sw.js` (offline),
  `manifest.webmanifest`, två ikoner och `delningsbild.png` (1200×630).
- Ikoner: `python3 verktyg/ikon-kanslor.py`
- Rösten är inspelade mp3-filer (Shipholm TTS); ingen talsyntes i webbläsaren.
- Testkrok: `window.__k` (`state()`, `hits()`, `start()`, `tapK(i)`, `tapA(i)`, `next()`, `fri(k)`).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
