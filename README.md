# LLM Evaluation Harness

## Problem

LLM answers are hard to score automatically, because a correct answer can be written in many ways. This project compares exact match and an LLM judge on closed-book TriviaQA questions, and checks the judge against my own labels. It also compares two prompts.

On the 50-question test set, exact match scored **Prompt A** at **2%** while the LLM judge scored the exact same answers at **86%** (**68%** vs. **82%** on **Prompt B**), showing how strongly answer format alone can distort strict text matching.

![Exact Match vs. LLM Judge on the TriviaQA test set](results/llm_eval_linkedin_chart.png)

## Setup

Requires Python 3.11+ and a Gemini API key from Google AI Studio.

```bash
git clone [https://github.com/YousefAlaaAli/llm-eval-harness.git](https://github.com/YousefAlaaAli/llm-eval-harness.git)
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

The notebooks in `notebooks/` are numbered in the order of the work (`01` to `06`). Their outputs are already saved in `data/` and `results/`, and some cells will not overwrite existing files.

## Methodology

**Data:** `lighteval/trivia_qa` (`rc.nocontext`, validation file; from the [TriviaQA paper](https://arxiv.org/abs/1705.03551), 2017). The file has 17,944 rows but only 9,960 unique `question_id` values. I kept the first row for each ID.

**Sample:** 100 questions (seed 42), split into 50 dev and 50 test. Prompts were chosen using dev only.

**Model:** `gemini-3.5-flash-lite`, temperature 0.

**Prompt A (baseline):**

> Answer the question.

**Prompt B:**

> Answer with only the name or fact asked for, with no explanation. If you are not sure, answer with 'I don't know'.

**Exact match:** answers and aliases are lowercased, punctuation and articles (a, an, the) are removed, and extra spaces are collapsed. An answer is correct only if it equals one of the aliases after this step.

**Labeling rules:** see [results/labeling_rules.md](results/labeling_rules.md).

**Labels:** 40 test outputs (20 per prompt, shuffled) were labeled as correct, incorrect, or abstained. I then labeled 20 other test outputs without AI as an independent check.

**LLM judge:** `gemma-4-31b-it`, temperature 0. The judge prompt was checked on dev and then frozen before running on test.

## Results

Test set, 50 questions per prompt:

| Prompt | Exact match | Judge: correct | Judge: incorrect | Judge: abstained |
| ------ | ----------- | -------------- | ---------------- | ---------------- |
| A      | 1/50 (2%)   | 43/50 (86%)    | 7                | 0                |
| B      | 34/50 (68%) | 41/50 (82%)    | 9                | 0                |

The large exact match gap mostly reflects answer format: Prompt A gives long sentences, which rarely equal an alias even when they contain the right answer. The judge scores are close, so this test does not show that either prompt is more accurate. The "I don't know" instruction in Prompt B did not lead to any abstention on the test set, according to the judge.

The judge can also handle outdated reference answers: on question `qb_8861` (Lithuania's currency), the TriviaQA reference answers were outdated, yet `gemma-4-31b-it` marked the current currency (euro) as correct for both prompts (noting in Prompt B that Lithuania adopted the euro on January 1, 2015).

**Judge vs. my labels** (positive class = correct):

| Set                                       | n   | Agreement | Precision | Recall | F1   | Cohen's kappa |
| ----------------------------------------- | --- | --------- | --------- | ------ | ---- | ------------- |
| Main labels (Gemini used during labeling) | 40  | 40/40     | 1.00      | 1.00   | 1.00 | 1.00          |
| Independent check (no AI)                 | 20  | 19/20     | 1.00      | 0.94   | 0.97 | 0.77          |

On the 20-item check, the judge and I disagreed on one factual answer (`qw_13663`, Prompt A, about QI): the model answered with generic terms ("panellists" / "guests") instead of "Bantermeisters". I originally marked it `correct`, and the judge marked it `incorrect`. After seeing the judge's label and checking a fan wiki, I now agree with the judge. To keep the test evaluation unbiased, I kept my original label in the reported numbers and did not modify or re-run the judge prompt or models afterward.

## Error analysis

The 18 outputs that the judge marked as incorrect (16 from test + 2 from dev) were grouped by hand:

| Category           | Prompt A | Prompt B |
| ------------------ | -------- | -------- |
| Wrong fact         | 7        | 9        |
| Misread question   | 1        | 0        |
| Ambiguous question | 0        | 1        |

- **Wrong fact (Prompt B):** asked who hosts the TV quiz show "Cleverdicks", the model answered "Annabel Giles", but the reference is "Ann Widdecombe".
- **Misread question:** asked what a Paris grocer stabbed his wife with, the model explained why he did it (she refused to make coffee), but the reference is "a wedge of hard cheese".

## Limitations

- The sample is small (50 test questions), so small differences between prompts may be due to chance.
- Only one dataset, one answering model, and one judge model (`gemma-4-31b-it`) are tested.
- I was the only annotator. I used Gemini while labeling the main 40 outputs, including for the notes, so those labels are not independent.
- The labeling was not fully blind, because the answer length often shows which prompt was used.
- Both label sets contain very few non-correct answers, so one item can change kappa a lot.
- The judge and the answering model both come from Google, so they may share the same mistakes.
- TriviaQA aliases are not always reliable. For example, one question has the reference answer SW19, but its aliases also include SW15 and SW17.
- Exact match can mark a correct answer as wrong when the wording is different, for example "Chris Columbus" instead of "Christopher Columbus".
