# How ChatGPT Actually Works: companion notebooks

Runnable code for every example in the video, one notebook per scene.

| Notebook | Video scene | Needs |
|---|---|---|
| `01_tokens.ipynb` | 3. Tokens and BPE (1:00) | tiktoken (downloads the tokenizer on first run) |
| `02_embeddings_and_positions.ipynb` | 4. Embeddings and positions (3:15) | numpy, matplotlib |
| `03_attention.ipynb` | 5. Attention, Q/K/V, river bank (5:15) | numpy, matplotlib |
| `04_transformer_block.ipynb` | 6. The transformer block (8:30) | numpy, matplotlib |
| `05_prediction_and_sampling.ipynb` | 7. Temperature, top-p, real GPT-2 generation, KV cache (10:00) | numpy, matplotlib; part 2: torch, transformers (~500 MB GPT-2 download) |
| `06_training_and_hallucinations.ipynb` | 8. Loss, gradient descent, hallucinations (12:00) | numpy, matplotlib |

## Run them

**Google Colab (easiest):** upload a notebook and choose Runtime → Run all. Each notebook installs what it needs in its first cell.

**On your computer:**

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
