# DistilBERT and Vision Transformers | Model comparison

**Objective.** Compare sequence models for news classification and compare pretrained vision attention with a small CNN for image classification. This is guided ITAI 2376 coursework.

**My work.** I completed and documented the model runs, compared per-class results and training behavior, experimented with hyperparameters, and visualized ViT attention. Tools include Python, PyTorch, TorchVision, Hugging Face Transformers and Datasets, NumPy, pandas, and Matplotlib.

| Task | Dataset and split | Verified saved result |
| --- | --- | --- |
| News topic classification | AG News, 8,000 training and 2,000 test examples, shuffled with seed 42 | DistilBERT reached **90.65%** at epoch 3. Saved final epoch results for the LSTM and GRU runs were 79.35% and 82.45%. |
| Image classification | CIFAR-10, first 2,000 training and 1,000 test examples from the official splits | Vision Transformer reached **96.30%** at epoch 2. The small CNN's saved final epoch reported **35.20%**. |


## Reproduction notes

The academic workflow uses PyTorch, TorchVision, Transformers, Datasets and Accelerate in Colab. It downloads AG News, CIFAR-10 and pretrained weights from their respective providers. The saved epoch logs support the metrics above. The notebook and dataset contents are outside this documentation release.

## Limitations

These are subset results from one academic workflow. Pretraining, model scale and training time differ across architectures. The runs inspected test accuracy during training, so claims about generalization need a fresh validation and test protocol. The original summary chart used hard-coded values that differed from the final logs.
