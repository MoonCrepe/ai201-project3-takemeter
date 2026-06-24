# Rutgers TakeMeter

## Community

This project analyzes posts from the Rutgers University subreddit (r/rutgers). The goal is to classify posts into three categories that represent common types of discussion within the community.

## Labels

### advice_request

Posts asking for help, recommendations, guidance, opinions, or answers to a question.

Examples:

* "Should I take CS112 with Centeno?"
* "Incoming freshman schedule - Busch to Livingston feasible?"

### experience_share

Posts primarily sharing a personal experience, opinion, frustration, success, or story.

Examples:

* "The buses were terrible today."
* "My Engineering GPA..."

### information

Posts providing announcements, opportunities, events, resources, updates, or news.

Examples:

* "Registration opens Monday."
* "Public Service Announcement!!"

## Dataset

Total examples: 199

Label distribution:

| Label            | Count |
| ---------------- | ----- |
| advice_request   | 114   |
| information      | 53    |
| experience_share | 32    |

The dataset was manually collected from public posts on r/rutgers and manually labeled according to the label definitions above.

## Model

Base Model: distilbert-base-uncased

Hyperparameters:

* Epochs: 3
* Learning Rate: 2e-5
* Batch Size: 16

The model was fine-tuned using HuggingFace Transformers on Google Colab with a T4 GPU.

## Baseline Model

The baseline classifier used Groq's Llama 3.3 70B model in a zero-shot setting. The model was provided with the label definitions and asked to classify each test example without task-specific training.

Baseline Accuracy: 93.3%

## Fine-Tuned Model Results

Fine-Tuned DistilBERT Accuracy: 56.7%

## Comparison

| Model                              | Accuracy |
| ---------------------------------- | -------- |
| Llama 3.3 70B (Zero-Shot Baseline) | 93.3%    |
| Fine-Tuned DistilBERT              | 56.7%    |

The fine-tuned model performed significantly worse than the zero-shot baseline.

## Confusion Matrix

| True Label       | Predicted Advice | Predicted Experience | Predicted Information |
| ---------------- | ---------------- | -------------------- | --------------------- |
| advice_request   | 17               | 0                    | 0                     |
| experience_share | 5                | 0                    | 0                     |
| information      | 8                | 0                    | 0                     |

The model predicted every test example as advice_request.

## Error Analysis

### Error 1

Post: "Important Announcement about Add Drop"

True Label: information

Predicted Label: advice_request

The model appears to associate academic topics with requests for help, causing announcements to be misclassified.

### Error 2

Post: "Research participants"

True Label: information

Predicted Label: advice_request

The title contains very little context. Without the post body, the model could not identify that it was advertising a research opportunity.

### Error 3

Post: "Why do asynchronous professors do synchronous things in an online course?"

True Label: experience_share

Predicted Label: advice_request

Although phrased as a question, the post is primarily expressing frustration rather than asking for advice. The model relied on question wording rather than intent.

## Reflection

I intended the model to distinguish between advice requests, personal experiences, and informational posts. However, the fine-tuned model learned a strong bias toward the majority class, advice_request. The confusion matrix showed that the model predicted every test example as advice_request.

The baseline Llama model substantially outperformed the fine-tuned model. This suggests that the dataset was too small and imbalanced for DistilBERT to learn reliable distinctions between the three classes. Future improvements would include collecting more examples, balancing the labels, and including full post text rather than only titles.

## AI Usage

ChatGPT was used to:

1. Review and refine label definitions.
2. Help identify ambiguous edge cases between labels.
3. Assist with interpretation of model evaluation results and error patterns.

All labels in the final dataset were reviewed and assigned manually by the author.
