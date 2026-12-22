# LLM Evaluation Harness

## Problem

LLM answers are hard to score automatically, because a correct answer can be written in many ways. This project compares exact match and an LLM judge with manual human labels on closed-book TriviaQA questions. It also compares two prompts.

**Status:** work in progress.

## Setup

Requires Python 3.11+ and a Gemini API key from Google AI Studio.

```bash
git clone https://github.com/YousefAlaaAli/llm-eval-harness.git
cd llm-eval-harness
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
pip install ipykernel
```

Create a `.env` file in the project root:

```
GEMINI_API_KEY=your_key_here
```

Run the notebooks in `notebooks/` in order. The answer files are already in `results/`.

## Methodology

**Data:** `lighteval/trivia_qa` (`rc.nocontext`, validation file). The file has 17,944 rows but only 9,960 unique `question_id` values. I kept the first row for each ID.

**Sample:** 100 questions (seed 42), split into 50 dev and 50 test. Prompts are tuned on dev only.

**Model:** `gemini-3.5-flash-lite`, temperature 0.

**Prompt A (baseline):**

> Answer the question.

**Prompt B:**

> Answer with only the name or fact asked for, with no explanation. If you are not sure, answer with 'I don't know'.

**Planned evaluation:** normalized exact match with aliases, manual labels on 40 blind outputs, and an LLM judge. The judge will be compared with the manual labels using a confusion matrix, precision, recall, F1, and Cohen's kappa.

## Results

Not available yet.

## Limitations

- The sample is small (50 test questions), so small differences between prompts may be due to chance.
- Only one dataset and one answering model are tested.
