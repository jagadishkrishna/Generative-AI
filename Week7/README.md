# Week 7: GPT-2 Next-Token Probabilities

This script uses GPT-2 to inspect the five most likely next tokens for a set of
sample prompts. It prints each candidate token, its token ID, and its
probability, then writes the results to a CSV file.

## Requirements

- Python
- The packages listed in `requirements.txt` (`torch` and `transformers`)
- Internet access on the first run to download the GPT-2 tokenizer and model

## Setup

Open PowerShell in this `Week7` folder and install the dependencies:

```powershell
python -m pip install -r requirements.txt
```

## Run

From the `Week7` folder, run:

```powershell
python main.py
```

The script loads `openai-community/gpt2`, evaluates the prompts defined in
`main.py`, and prints the top five next-token candidates for each prompt.

## Output

The results are saved to `week7_probability_results.csv` in the current
working directory. Run the script from this folder to save the CSV here.
