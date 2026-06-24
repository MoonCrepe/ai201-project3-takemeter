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
* "gonna get a b in a class that was supposed to be an easy a😞"

### information

Posts providing announcements, opportunities, events, resources, updates, or news.

Examples:

* "Registration opens Monday."
* "CONGRATULATIONS TO THE CLASS OF 2026!!"

## Dataset

Total examples: 200

Label distribution:

| Label            | Count |
| ---------------- | ----- |
| advice_request   | 114   |
| information      | 54    |
| experience_share | 32    |

The dataset was manually collected from public posts on the Rutgers subreddit and manually labeled according to the definitions above.

## Model

Base Model: distilbert-base-uncased

Hyperparameters:

* Epochs: 3
* Learning Rate: 2e-5
* Batch Size: 16

The model was fine-tuned using HuggingFace Transformers on Google Colab with a T4 GPU.

## Baseline Model

The baseline classifier used Groq's Llama 3.3 70B model in a zero-shot setting.

### Baseline Results

| Label            | Precision | Recall | F1   |
| ---------------- | --------- | ------ | ---- |
| advice_request   | 0.94      | 0.94   | 0.94 |
| experience_share | 0.80      | 0.80   | 0.80 |
| information      | 0.88      | 0.88   | 0.88 |

Overall Accuracy: **90.0%**

## Fine-Tuned Model Results

| Label            | Precision | Recall | F1   |
| ---------------- | --------- | ------ | ---- |
| advice_request   | 0.57      | 1.00   | 0.72 |
| experience_share | 0.00      | 0.00   | 0.00 |
| information      | 0.00      | 0.00   | 0.00 |

Overall Accuracy: **56.7%**

## Model Comparison

| Model                          | Accuracy |
| ------------------------------ | -------- |
| Groq Llama 3.3 70B (Zero-Shot) | 90.0%    |
| Fine-Tuned DistilBERT          | 56.7%    |

Fine-tuning regression: **-33.3%**

The fine-tuned model performed substantially worse than the baseline model.

## Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

| True Label       | Predicted Advice | Predicted Experience | Predicted Information |
| ---------------- | ---------------- | -------------------- | --------------------- |
| advice_request   | 17               | 0                    | 0                     |
| experience_share | 5                | 0                    | 0                     |
| information      | 8                | 0                    | 0                     |

The confusion matrix shows that the model predicted every test example as advice_request.

## Error Analysis

### Error 1

Post: "Important Announcement about Add Drop"

True Label: information

Predicted Label: advice_request

This title contains little context. The model appears to associate academic topics with advice requests instead of announcements.

### Error 2

Post: "DON'T get an English degree here. Please."

True Label: experience_share

Predicted Label: advice_request

Although the post is sharing a personal opinion and experience, the wording resembles advice, causing the model to misclassify it.

### Error 3

Post: "Why do asynchronous professors do synchronous things in an online course?"

True Label: experience_share

Predicted Label: advice_request

The model relied heavily on the question format and failed to recognize that the post was expressing frustration rather than seeking advice.

## Reflection

I intended the model to distinguish between advice requests, personal experiences, and informational posts. However, the fine-tuned model learned a strong bias toward the majority class, advice_request. The confusion matrix shows that the model predicted every test example as advice_request.

The baseline Groq model significantly outperformed the fine-tuned DistilBERT model. This suggests that the dataset was too small and somewhat imbalanced for effective fine-tuning. Additional training examples and a more balanced dataset would likely improve performance.

## Repository Files

* planning.md
* README.md
* rutgers_dataset.csv
* evaluation_results.json
* confusion_matrix.png

## AI Usage

ChatGPT was used to:

1. Explain the project requirements and Colab notebook.
2. Help troubleshoot training and dataset issues.
3. Assist in understanding evaluation metrics and confusion matrices.
4. Help analyze model failures and organize the final report.

All dataset labels were reviewed and assigned manually by the author.
