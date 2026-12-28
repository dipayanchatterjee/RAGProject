# MP1: Prompt Lab

Compares four prompting strategies (zero-shot, few-shot, structured and
chain-of-thought) at extracting company, role and minimum years of
experience from 10 job postings.

## How to run
1. Install the packages: pip install -r requirements.txt
2. Set the OPENAI_API_KEY environment variable.
3. Open mp1_prompt_lab.ipynb and choose Run All.

## How to read the results
- Accuracy: how many of the 3 fields match the golden set
- Parse rate: how often the reply contained valid JSON
- Judge score: 1 to 4, given by gpt-4o
- Years exact: how often the years matched before any cleaning
- Cost covers the 40 strategy calls, not the judge calls

## Choices I made
- The brief shows the judge score out of 25, but the starter uses 1 to 4.
  I used 1 to 4.
- Scoring ignores capitals, extra spaces and a final full stop.
- Text such as "7+ years" or "3-5 years" counts as its first number.
- Numbers written as words, such as "three years", are not converted, so
  they count as wrong.
