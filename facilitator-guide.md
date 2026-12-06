# Facilitator Guide

## At a glance

| | |
|---|---|
| **Audience** | Middle and high school students (grades 7–12) |
| **Group size** | 8–25 students, working in pairs |
| **Format** | 3 sessions × 60 minutes (can run weekly or as one half-day event) |
| **Prerequisites** | None. No coding experience needed. |
| **Facilitators** | 1 lead plus 1 helper per ~10 students |

## Learning goals

By the end, students should be able to:

1. Explain in their own words that AI models learn patterns from examples (data), and that what they learn depends on that data.
2. Describe three ways AI systems fail: biased data, confident wrong answers ("hallucinations"), and being persuaded to break their own rules.
3. Apply a short checklist for using AI responsibly: protect private information, verify answers, and disclose AI use.

## Before the workshop

- [ ] **Get approval.** Talk to your club sponsor first, then follow your school's process for running an event, which may include an administrator's sign-off and a notice to parents. Share this guide with them.
- [ ] **Check your school's AI policy.** Follow it throughout. If students aren't allowed to use chatbots, the workshop still works, because the only hands-on AI tools are the Colab notebooks, which train small models on built-in data and never use a chatbot.
- [ ] **Book devices.** Students need laptops or Chromebooks with a browser. Google Colab requires a Google account; a school account usually works. If Colab is blocked, use the unplugged alternatives in each session plan.
- [ ] **Test the notebooks** on a school device, on the school network, the week before.
- [ ] **Print handouts:** [rule-breaker role cards](handouts/rule-breaker-cards.md) (one set per group of 3), [responsible AI checklist](handouts/responsible-ai-checklist.md) (one per student), and [fact-check relay sheets](handouts/fact-check-relay.md).
- [ ] **Prepare the survey.** Copy the [feedback survey](survey/feedback-survey.md) into an anonymous form. Get school permission before collecting any feedback from students.

## Running the sessions

| Session | Big question | Hands-on activity |
|---|---|---|
| [1. How models learn](sessions/session-1-how-models-learn.md) | How can a computer learn to read handwriting? | Train a digit classifier in Colab |
| [2. Where models fail](sessions/session-2-where-models-fail.md) | Why do AI systems make mistakes, and who is affected? | Train on biased data; role-play "talk the bot out of its rules" |
| [3. Using AI responsibly](sessions/session-3-using-ai-responsibly.md) | How should *we* use AI? | Fact-check relay; write class AI guidelines |

**Facilitation tips**

- Pair students so that one drives the keyboard and one navigates, and have them switch halfway.
- Ask "how do you know?" more than you explain. The notebooks are designed so students discover the key ideas by changing one thing and observing what happens.
- Normalize mistakes. If a notebook cell errors, that is a good moment to show that debugging is part of working with computers.
- Keep any chatbot demos facilitator-only, use a school-approved tool, and prepare them in advance.

## Safety and privacy

- Students never enter personal information into any tool during the workshop.
- The notebooks use only the public handwritten-digits dataset that ships with scikit-learn. No student data is collected or uploaded.
- The survey is anonymous. Don't ask for names, and don't publish individual responses.

## Adapting

- **Middle school:** skip the code-reading parts of the notebooks and just run the cells, and spend more time on the role-play and fact-check relay.
- **Advanced high school:** add the "challenge" cells in each notebook, and connect Session 2 to current research on AI agents and prompt injection.
- **Short on time:** run Sessions 2 and 3 only, and demonstrate Session 1's notebook on a projector.

## Measuring impact

Track the number of students reached, and compare the anonymous pre- and post-surveys (questions 1–5 are repeated). Note what worked and what to change after each run.
