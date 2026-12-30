# From raw text to a fine-tuned model

**Pakistan Engineering Council, Generative AI Course, Cohort 3, week 3, main session 2.** 1 September 2025

Led by Muhammad Ibrahim Qasmi, with Hassan Mehmood. [Watch the class](https://www.youtube.com/watch?v=k9wvxjB7Y-I) (1:59) · [Slides](https://docs.google.com/presentation/d/1TEmqvzENlDClR8lWQ3naNp6eG4zYiJnK6x946FGuup4/edit?usp=sharing) · [The model from the class](https://huggingface.co/ibrahim313/my-imdb-sentiment-analyzer)

## The whole class in one picture

```mermaid
flowchart TB
    A["Raw review<br/><i>'This MOVIE was &lt;b&gt;amazing&lt;/b&gt;! I can't believe it'</i>"]:::eg --> B["<b>Clean the text</b><br/>remove HTML, open up short forms,<br/>lowercase, drop symbols and extra spaces"]:::key
    B --> C["Clean review<br/><i>'this movie was amazing i cannot believe it'</i>"]:::eg
    C --> D["<b>Tokenize</b><br/>text becomes numbers"]:::key
    D --> E["<b>Fine-tune DistilBERT</b><br/>2,000 reviews, 3 rounds,<br/>80% to learn, 20% to test"]:::key
    E --> F["Your own model<br/><i>'I loved every minute' → POSITIVE</i>"]:::eg
    classDef key fill:#0ea5e9,stroke:#0369a1,color:#ffffff
    classDef eg fill:#fef9c3,stroke:#ca8a04,color:#1f2937
```

Why fine-tune? The model already knows English. You only teach it your task, so 2,000 examples and one free GPU are enough.

## Do it yourself

1. Download the [IMDB dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) (50,000 reviews) and upload it to Colab.
2. Run [`01-clean-the-text.ipynb`](01-clean-the-text.ipynb). It cleans the first 5,000 reviews and saves them.
3. Run [`02-fine-tune-the-model.ipynb`](02-fine-tune-the-model.ipynb) on a GPU. It reads the clean file, trains the model and lets you test your own sentences.

The same two notebooks are on Kaggle, ready to run: [cleaning the reviews](https://kaggle.ibrahimqasmi.com/code/imdb-50k-reviews-cleaning-tutorial-beginner-level) and [fine-tuning DistilBERT](https://kaggle.ibrahimqasmi.com/code/distilbert-fine-tuning-on-imdb-50k-nlp-tutorial).

People in the class reached 87%+ accuracy and put their own model on Hugging Face.

**Challenge:** train it on reviews of something you know well. What does it get wrong?

First published as [genai-cohort-labs](https://github.com/muhammadibrahim313/genai-cohort-labs), made together with Hassan Mehmood.
