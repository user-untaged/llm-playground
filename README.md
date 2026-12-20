# LLM Playground

A single-file clone of the Groq console playground that makes real, streaming LLM calls from your browser. Built as teaching material for first-year engineering students, with an emphasis on readable code.

**Live demo:** https://llm-playground-prime-4bc4.vercel.app

## Features

- Explore zero-shot, one-shot and few-shot prompting.
- Adjust temperature, maximum tokens and stop sequences.
- Inspect the JSON request sent to the model.
- Stream model responses and reasoning output where supported.
- Use web search with supported gpt-oss models.
- View time to first token, tokens per second and token usage.
- Export the current request as a cURL command or Python script.

## Quick start

1. Get an API key from the [Groq console](https://console.groq.com/keys).
2. Open the [live demo](https://llm-playground-prime-4bc4.vercel.app).
3. Paste your API key and press **Submit**.

To run locally, open `index.html` in a browser. No build step or package installation is required.

## Project structure

```
index.html   Complete application (HTML, CSS and JavaScript)
LICENSE      MIT license
```

## Deploy

This is a static site. Import the repository into [Vercel](https://vercel.com/new) or another static hosting provider. No build settings are required.

## API key handling

The key is entered at runtime and sent to the Groq API. It is not written into the project files. The optional remember-key setting stores it in the current tab's session storage.

## Attribution

This repository is a copy of [srivathsa12/llm-playground](https://github.com/srivathsa12/llm-playground). The original MIT license and copyright notice are retained.

## License

MIT. See [LICENSE](LICENSE).
