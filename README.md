# Legal-Llama: Contract Entity Extraction



**Legal-Llama** is a specialized Large Language Model (LLM) fine-tuned to automate the extraction of critical legal entities from long-form commercial contracts. 

## Project Objective
Reviewing legal contracts is manual and error-prone. This project leverages **Parameter-Efficient Fine-Tuning (PEFT)** to adapt a general-purpose LLM (Llama 3.1 8B) into a specialized legal analyst capable of identifying:
* **Contracting Parties**
* **Agreement Dates**
* **Governing Law Jurisdictions**

## Technical Approach
* **Base Model:** `unsloth/Meta-Llama-3.1-8B-bnb-4bit` (Quantized for efficiency).
* **Dataset:** [CUAD (Contract Understanding Atticus Dataset)](https://huggingface.co/datasets/umarbutler/better-cuad).
* **Fine-Tuning Method:** QLoRA (Rank 16, Alpha 16) via the **Unsloth** library.
* **Infrastructure:** Trained on a single NVIDIA T4 GPU (Google Colab Free Tier).



## Sample Inference:
> **Input:** *"This Agreement is made on the 12th of Jan, 2026 between Alpha Corp and Beta Ltd, governed by NY Law..."*
>
> **Model Output:** > `Parties: Alpha Corp, Beta Ltd | Date: 12th Jan 2026 | Law: New York`

