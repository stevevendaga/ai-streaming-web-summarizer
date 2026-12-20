# Streaming AI summaries of web articles

An HTTP fetch and HTML parser feed a streaming completion into a live Markdown display.

[Read the notebook](main.ipynb)

## Try it

Use a public article and watch the same display update as chunks arrive. Compare the final text with the article.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.

The notebook sends up to 16,000 characters of page text to OpenAI. Treat page instructions and generated claims as untrusted.
