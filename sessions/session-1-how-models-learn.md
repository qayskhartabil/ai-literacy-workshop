# Session 1: How Models Learn

**Big question:** How can a computer learn to read handwriting?
**Time:** 60 minutes · **Materials:** devices with Colab, projector, [notebook](../notebooks/session1_train_a_classifier.ipynb)

## Plan

| Time | Activity |
|---|---|
| 0–5 | **Pre-survey** (anonymous, questions 1–5) |
| 5–12 | **Hook: "Is it a 3 or an 8?"** Show a few messy handwritten digits. Ask: how would you write rules for a computer to tell them apart? Collect rules on the board ("an 8 has two loops"), then show a digit that breaks each rule. |
| 12–20 | **Mini-lesson: learning from examples.** Instead of writing rules, we show the computer thousands of labeled examples and let it find the patterns. Introduce *training data*, *test data*, and *accuracy*. |
| 20–45 | **Notebook in pairs.** Train a classifier, test it, look at its mistakes, then retrain with less data. |
| 45–55 | **Debrief** (questions below) |
| 55–60 | **Exit ticket:** "In one sentence, how did the model learn?" |

## Slide outline

1. Title: *How Do Machines Learn?*
2. Show 6 messy handwritten digits: "What number is each one?"
3. "Write a rule." Then show the counterexamples.
4. Rules vs. examples: a diagram of labeled examples → model → prediction
5. Training data vs. test data: "Why can't we test on the examples the model studied?" (Like a quiz using the exact homework problems.)
6. Accuracy = correct predictions ÷ total predictions
7. Notebook instructions and pair roles (driver / navigator)
8. Debrief questions

## Notebook guide

The notebook has five steps. Each step is one or two cells to run, plus a question to answer with your partner.

1. **Look at the data.** 1,797 small images of handwritten digits, 8×8 pixels each.
2. **Split** into training (75%) and test (25%) sets.
3. **Train** a model and measure test accuracy (about 97–98%).
4. **Inspect mistakes.** Which digits get confused, and do the mistakes look understandable?
5. **Experiment.** Retrain with only 20, 50, or 100 training examples. How does accuracy change?

## Debrief questions

- What did the model actually learn? Does it "know" what a 3 is?
- Why did accuracy drop with fewer examples?
- The model got some digits wrong that a person would get right. Why might that be?
- Where else could "learning from examples" be used? Where could it go wrong? (This sets up Session 2.)

## Unplugged alternative (no devices)

Give pairs 20 hand-drawn digit cards with labels and 10 without. Each pair writes a "model" (a short list of rules learned from the labeled cards), then swaps with another pair to "test" it on the unlabeled cards and compute accuracy.
