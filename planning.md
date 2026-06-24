# Project Planning

## Community

I chose r/rutgers as my online community. This community is active, public, text-heavy, and contains many different types of student discourse involving classes, professors, registration, housing, commuting, and campus life.

## Labels

### advice_request
A post is labeled advice_request if the main purpose is asking for help, recommendations, opinions, or guidance.

Examples:
- Should I take CS112 with this professor?
- What's the easiest HST course?

### experience_share
A post is labeled experience_share if the main purpose is sharing a personal experience, story, complaint, or reaction.

Examples:
- The buses were terrible today.
- My first semester was much harder than expected.

### information
A post is labeled information if the main purpose is providing factual information, announcements, reminders, or direct answers.

Examples:
- Registration opens on Monday.
- The dining hall closes at 8 PM during break.

## Hard Edge Cases

If a post shares an experience and asks for advice, I will label it advice_request if the primary goal is getting help. Otherwise, I will label it experience_share.

Example:
"I've been struggling in CS112 all semester. Should I drop the course?"

Decision:
advice_request

## Data Collection Plan

I will collect at least 200 public posts or comments from r/rutgers. I will aim for approximately:

- 70 advice_request
- 65 experience_share
- 65 information

If one label is underrepresented, I will collect additional examples from that category.

## Evaluation Metrics

I will use:
- Accuracy
- Per-class F1 score
- Confusion matrix

Accuracy measures overall performance. F1 scores measure performance on each label individually. The confusion matrix helps identify which labels are confused most often.

## Definition of Success

I will consider the project successful if the fine-tuned model performs better than the zero-shot baseline and achieves at least 70% accuracy with reasonable per-class F1 scores.

## AI Tool Plan

I will use AI tools to:
1. Stress-test label definitions.
2. Assist with pre-labeling examples that I will manually review.
3. Analyze error patterns after evaluation.

All final labeling decisions will be made manually.
