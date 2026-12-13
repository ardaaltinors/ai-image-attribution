# Detection and Open-Set Source Attribution of AI-Generated Images

Arda Altınörs · SWE 583 · Boğaziçi University

1. [Detection](01_detection.ipynb) · Is the image real or AI-generated? I compared a small CNN with a pretrained ViT.
2. [Attribution](02_attribution.ipynb) · Which generator made it? I used LoRA and tested a sixth class for other generators.

Run both notebooks in Jupyter with `RETRAIN = False`. They use the predictions in `results/` and run on CPU. Training requires the original OpenFake crops.
