# Md. Aber Islam — AI/ML Engineering Portfolio

Live site: <https://iamaber.github.io/portfolio-website/>

This repository publishes my static GitHub Pages portfolio (`index.html`, `404.html`, `styles.css`, and `resume.pdf`). It highlights work across production AI agents, custom MCP servers, self-hosted LLM serving with vLLM and Kubernetes, real-time Voice AI, Bangla NLP, retrieval-augmented generation (RAG), model fine-tuning, and computer vision.

## Run locally

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Validate

Matches the CI validation gate in [`.github/workflows/jekyll-gh-pages.yml`](.github/workflows/jekyll-gh-pages.yml):

```bash
npx --yes html-validate@9.7.1 index.html 404.html
npx --yes linkinator@6.1.2 index.html --recurse --retry --retry-errors --retry-errors-count 3 --skip "linkedin\.com" --verbosity error
```

## Licence

The source code is released under the MIT licence ([LICENSE](LICENSE)). The written content and `resume.pdf` are all rights reserved ([CONTENT-LICENSE](CONTENT-LICENSE)).
