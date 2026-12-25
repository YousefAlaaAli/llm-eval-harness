# LLM Evaluation Harness

## Problem

LLM answers are hard to score automatically, because a correct answer can be written in many ways. This project compares exact match and an LLM judge with manual human labels on closed-book TriviaQA questions. It also compares two prompts.

**Status:** work in progress.

- [x] Sampling (50 dev / 50 test)
- [x] Answer generation with both prompts
- [x] Exact match on dev
- [x] Manual labeling
- [ ] LLM judge
- [ ] Final evaluation on test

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

Run the notebooks in order: `01_sampling`, `02_answers`, `03_exact_match`. The answer files are already in `results/`.

## Methodology

**Data:** `lighteval/trivia_qa` (`rc.nocontext`, validation file). The file has 17,944 rows but only 9,960 unique `question_id` values. I kept the first row for each ID.

**Sample:** 100 questions (seed 42), split into 50 dev and 50 test. Prompts are tuned on dev only.

**Model:** `gemini-3.5-flash-lite`, temperature 0.

**Prompt A (baseline):**

> Answer the question.

**Prompt B:**

> Answer with only the name or fact asked for, with no explanation. If you are not sure, answer with 'I don't know'.

**Exact match:** answers and aliases are lowercased, punctuation and articles (a, an, the) are removed, and extra spaces are collapsed. An answer is correct only if it equals one of the aliases after this step.

**Labeling rules:** see [results/labeling_rules.md](results/labeling_rules.md).

**Manual labels:** I labeled 40 test outputs (20 per prompt, shuffled) as correct, incorrect, or abstained, using the labeling rules.

**Planned evaluation:** an LLM judge, compared with the manual labels using a confusion matrix, precision, recall, F1, and Cohen's kappa.

## Results

Final test results are not available yet.

## Limitations

- The sample is small (50 test questions), so small differences between prompts may be due to chance.
- Only one dataset and one answering model are tested.
- TriviaQA aliases are not always reliable. For example, one question has the reference answer SW19, but its aliases also include SW15 and SW17.
- Exact match can mark a correct answer as wrong when the wording is different, for example "Chris Columbus" instead of "Christopher Columbus".
- I was the only annotator. I chose the labels myself, and Gemini wrote the notes that explain them.
- The labeling was not fully blind, because the answer length often shows which prompt was used.
