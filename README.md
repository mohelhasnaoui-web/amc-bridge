# AMC Bridge MVP 1.0

AMC Bridge is a browser-based proof of concept from Africa Media Commons. It explores how publishers can express permissions for AI content retrieval and how an AI workflow could respect those permissions, record its use of content, and account for publisher compensation.

## Live demo

[Open AMC Bridge](https://mohelhasnaoui-web.github.io/amc-bridge/)

1. Open **Rights & licences** to compare free, paid, and prohibited retrieval. Training permission is a separate setting.
2. Open **Agent lab** and run a request against the sample catalogue. Adjust the budget to see how licensing and cost affect which sources are selected.
3. Open **Usage receipts** to inspect the signed records. Use the receipt verification controls to check a signature.
4. Review the simulated revenue allocation and reset the demo data to start over.

## Run locally

Serve the repository root with `python -m http.server 8000`, then open `http://localhost:8000`. The demo uses a single HTML file with embedded CSS and JavaScript. It requires a modern browser with Web Crypto. The live demo runs over HTTPS.

## Prototype scope

The demo uses seeded sample data and browser-local storage. Retrieval, pricing, and revenue allocation are simulated. No live publisher feed, AI provider, payment processor, or server is required. A receipt signature verifies integrity against its included public key. It does not establish the identity of the signer or a legal licence.

## Fellowship context

This prototype accompanies Mohamed El Hasnaoui’s Mozilla Foundation Fellowship 2027–2028 application. Africa Media Commons is exploring infrastructure that gives publishers greater control over how their content is used in AI workflows.
