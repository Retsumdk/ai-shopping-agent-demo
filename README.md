# Demo build — AI Shopping Agent

Built bundle for the live demo. Source lives in the private client repo.

**Live:** <https://retsumdk.github.io/ai-shopping-agent-demo/>

An installable shopping agent that runs the product's *real Python engine* inside the browser tab. You describe
what you want to buy, the agent asks only the questions that can change the answer, reads a sample market,
shows what the evidence does and does not support, and lands on one option with its reasoning attached.
No server, no API key, nothing typed leaving the tab.

## What a visitor sees

The flow is five screens, and each one is a decision rather than decoration:

1. **Request** — "Say it the way you would say it to a friend." A budget, a size, a deadline and a
   don't-want list all become rules; *Use the example from the brief* fills in a complete one.
2. **Questions** — at most three, and only the ones that can flip the result ("Inside that budget, what should
   lead: price or quality?"). You can answer, say you are not sure, or let the agent pick — in which case the
   default is labelled as a default.
3. **Market** — the sample before any recommendation: 10 offers from 1 shop, 2 distinct variants, 8 duplicate
   listings collapsed, `USD 181.00 median, USD 164.00 to USD 198.00`. Under it sits the honest part — *what each
   rule costs you* ("category eq coat removes 2 of 4 options", "price lte 200.00 USD removes 1 of 4"), what the
   listings leave out ("size missing on 100% of 2 variants"), and a warning when the sample is too thin to
   describe a market at all.
4. **Options** and **Choice** — the ranking, with the evidence behind it.
5. **Passport** — sizes and avoided brands, used only with consent, and exportable or deletable from the page.
   Changing a requirement re-reads the shops from that rule forward and keeps the previous view as an earlier
   requirement version instead of overwriting it.

## How the Python engine gets into the browser

The shipped React client is unmodified: it calls `/api/v1/...` exactly as it does in production. `boot.js`
loads Pyodide 0.28.0 (a CPython build compiled to WebAssembly), installs `pydantic`, unpacks `py.zip` — the
`shopping_agent` package, 97 modules — into `/engine`, imports `shopping_agent.api.bridge`, and replaces
`window.fetch` for same-origin `/api/v1/*` and `/healthz` so each call is handed to `bridge.answer()`.

`bridge.answer()` runs the request through the same `dispatch()` router table the FastAPI service uses. Nothing
is re-implemented in JavaScript, which is why the demo cannot quietly disagree with the product.

| File | What it is |
|---|---|
| `index.html` | The shell: manifest, icons, the boot note, and the two scripts that start the engine |
| `boot.js` | Pyodide boot, the `py.zip` unpack, and the `fetch` shim described above |
| `py.zip` | The Python engine as shipped (~200 kB) |
| `assets/index-*.js`, `assets/index-*.css` | The product's built React client and its stylesheet |
| `manifest.webmanifest`, `sw.js`, `icons/` | Installable-PWA shell: the page and hashed assets are cached for offline open, API answers are never faked |
| `404.html`, `.nojekyll` | Serve the app on a deep link under GitHub Pages |

## What is demo, and what is real

Real: the engine, the rule engine behind the ranking, the clarifying questions, the market arithmetic, the
evidence drawer, the passport handling. Demo: the shops. The connectors serve a fixture market rather than
calling retailers, and the page says so instead of implying a live crawl — the ranking is only as good as the
offers it was given, and the market panel reports when those offers are too few to mean anything.

The first load needs a network connection to fetch Pyodide from jsDelivr and takes a few seconds; after that
the shell is cached. Everything you type stays in the tab, and there is no backend behind the page.

## The demo is checked against the product

`backend/tests/test_demo_bridge.py` and `backend/tests/test_demo_page.py` in the `ai-shopping-agent`
repository drive the bridge and the bundle: the same request answered through the HTTP route and through
`bridge.answer()` must agree, and the bundle must not point at a network or an absolute asset path that
breaks under `/<repo>/`.

## Run it locally

The bundle is built for the path `/ai-shopping-agent-demo/`, so serve it from a directory that contains it
under that name:

```bash
git clone https://github.com/Retsumdk/ai-shopping-agent-demo.git
mkdir -p site && cp -r ai-shopping-agent-demo site/ai-shopping-agent-demo
cd site && python3 -m http.server 8000
# open http://localhost:8000/ai-shopping-agent-demo/
```

The source of the engine and the client is the `ai-shopping-agent` repository; this repository holds the built
demo only.

## License

MIT — see [LICENSE](LICENSE). Questions: thebookmasterofficial@gmail.com
