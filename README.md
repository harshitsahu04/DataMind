# DataMind

Ask questions about any CSV file in plain English, and turn its columns into interactive charts.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/harshitsahu04/DataMind/blob/main/DataMind_Colab.ipynb)

![A DataMind chart of revenue by region, from the sample sales data](docs/screenshot.png)

## What it does

- **Data overview:** column types, missing values, summaries and correlations, worked out with pandas.
- **Ask questions:** the model writes and runs pandas code to answer you.
- **Visualizations:** bar, line, scatter, box, histogram, pie and correlation heatmap.
- **Auto insights:** a written report on patterns, data quality and next steps.

Three sample datasets are included: sales, employees and marketing campaigns.

## Run it

1. Open the notebook in Colab with the button above.
2. Get a free key from [console.groq.com](https://console.groq.com) and save it in Colab under the key icon as `GROQ_API_KEY`. Without that, the notebook asks for it.
3. Choose **Runtime > Run all**. The last cell shows the app and a temporary public link to it.

The install cell fixes the versions of LangChain and Gradio, because newer ones break this code.

## How it works

Questions go to a LangChain pandas agent running Llama 3.3 70B on Groq at temperature 0.1, with up to 8 steps for each answer. The overview and the charts don't use a model at all, so they are the same every time.

## Limits

- **It runs code written by the model.** That's reasonable in a Colab notebook, which is thrown away afterwards. Don't run it on a computer with anything important on it.
- Check any number that matters against the overview. Accuracy hasn't been measured.
- Parts of your data are sent to Groq, so don't upload anything private.

Built by [Harshit Sahu](https://harshitsahuportfolio.vercel.app).
