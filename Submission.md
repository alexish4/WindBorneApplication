# WindBorne Machine Learning Research Engineer Application

## Role preference

1. Applied Research
2. General
3. Model Evaluation

## ML idea I changed my mind about

I was initially excited by increasingly complex architectures, assuming complexity would improve molecular predictions. Repeated experiments showed that label quality, data splits, and representation choices mattered more. I shifted toward simpler baselines, controlled ablations, and stronger validation before adding complexity.

## Sidequest / initiative

I took ownership of turning CholBindNet from a research model into a usable web application, although deployment was outside my core research role. I built the inference workflow and deployed it with Docker, AWS, Linux, and Nginx. This made the work accessible to researchers and demonstrated its usefulness beyond a paper.

## Weather forecast usefulness

Higher average accuracy can still produce worse decisions if the model misses extremes, is poorly calibrated, smooths local events, or improves metrics users do not value. A forecast that lowers RMSE but underpredicts wind, rain, or uncertainty at critical times may be less useful for planning and risk management.

## How I changed my use of LLMs

I stopped relying on one-shot LLM prompts for document analysis after seeing plausible answers that lacked evidence or missed details in long PDFs. I built a retrieval-grounded workflow using parsing, chunking, embeddings, FAISS, and source context. The change made answers easier to verify and failures easier to diagnose.

## Favorite ML account

Sebastian Raschka (@rasbt)
