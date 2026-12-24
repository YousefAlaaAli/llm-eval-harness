# Labeling rules

## Labels

- **correct:** the answer is right and supported by the dataset reference, or by a reliable source if the reference is incomplete or wrong. Long answers are fine, as long as the extra text has no false or contradicting information.
- **incorrect:** the answer is wrong, or not clear or complete enough to be accepted as right. This includes answers with information that contradicts the right answer.
- **abstained:** the model says it does not know and does not guess (for example, "I don't know" or "There is not enough information"). The label depends on what is written, not on how easy the question is. Abstaining is not always the best response: it is better than an incorrect answer, but worse than a correct one.

## Specific cases

- More specific than the reference: correct only if a reliable source confirms that the whole answer is right for the question.
- More general than the reference: correct only if a reliable source supports it and it is still specific enough to answer the question.
- If the model says it is not sure but still guesses, label the guess (correct or incorrect), not abstained.
- If the answer gives two or more different options, it is incorrect. Different names for the same thing count as one answer.