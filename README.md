# AI Literacy Workshop

> **A hands-on workshop that teaches middle and high school students how AI models work, where they fail, and how to use them responsibly.**

Three 60-minute sessions with Colab notebooks that need no installation, unplugged activities, printable handouts, and an anonymous pre/post survey. No coding experience is needed, and no chatbot accounts are required for students.

## Sessions

| Session | Big question | Students do |
|---|---|---|
| [1. How models learn](sessions/session-1-how-models-learn.md) | How can a computer learn to read handwriting? | Train a neural network on handwritten digits, inspect its mistakes, and see what happens with less data |
| [2. Where models fail](sessions/session-2-where-models-fail.md) | Why do AI systems make mistakes, and who is affected? | Train on biased data and watch one group's accuracy collapse; role-play "talk the bot out of its rules" |
| [3. Using AI responsibly](sessions/session-3-using-ai-responsibly.md) | How should *we* use AI? | Fact-check AI answers, debate scenarios, and write class AI guidelines |

## Materials

```
facilitator-guide.md            setup, approvals, timing, safety, adapting for different grades
sessions/                       a plan, slide outline, and debrief questions for each session
notebooks/
  session1_train_a_classifier.ipynb
  session2_biased_data.ipynb
handouts/
  rule-breaker-cards.md         role-play cards for Session 2
  fact-check-relay.md           Session 3 activity, with an answer key
  responsible-ai-checklist.md   take-home checklist
survey/feedback-survey.md       anonymous pre/post survey
```

## What students see in the notebooks

Results from a test run of the notebooks:

- **Session 1:** a small neural network reads handwritten digits with about **98%** test accuracy. Trained on only 20 examples, it drops to about **51%**, which shows students that a model's "knowledge" comes from its data.
- **Session 2:** removing 95% of the 8s from the training data lowers overall accuracy only from **98% to 93%**, but accuracy on 8s falls from **88% to 40%**. The lesson is that you have to check results for each group, not just the average.

## Running the notebooks

Open [Google Colab](https://colab.research.google.com), choose **File → Upload notebook**, and select a notebook from the `notebooks/` folder. Everything they need (scikit-learn, NumPy, matplotlib) is already installed in Colab, and the only data used is the public handwritten-digits dataset that comes with scikit-learn.

## Plan

- [x] Outline the 3 sessions
- [x] Build session plans, notebooks, handouts, and survey
- [ ] Get approval from a club sponsor and the school
- [ ] Run the first workshop and collect anonymous feedback
- [ ] Revise and run it again (another club, a middle school, or a library)
- [ ] Publish results: number of students reached and pre/post survey changes

## License

Materials: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Feel free to reuse and adapt them with attribution.
