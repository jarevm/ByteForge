# Lab 03 Report: Transfer Learning for Image Classification - Week 3

**Team:** Team ByteForge · **Course:** CCSFEN1L Software Engineering 

## 1. Objective

In this exercise we fine-tuned a pretrained ResNet-18 on a small image dataset and compared it with the same network trained from scratch. We compared the two on learning curves, accuracy, macro F1 and training time, then looked closely at the images the fine-tuned model got wrong. The fine-tuned model is saved for reuse in Lab 08 (edge deployment) and Lab 09 (adversarial attacks).

## 2. Contributions

### Cabrera, Edrei Ansel N.
| Date | Contribution |
| --- | --- |
| --- | --- |
### Madanglog, John Rev D.
| Date | Contribution |
| --- | --- |
| 12-18-2026 | Ran the Lab 03 notebook in Colab (T4 GPU): converted the CIFAR-10 python files into train/val folders, built the data loaders, trained and timed both ResNet-18 models, plotted the learning curves, training time, computed macro F1, did the error analysis, and saved the fine-tuned weights |
### Nepomuceno, Julliana P.
| Date | Contribution |
| --- | --- |
| 11-29-2026 | Ran the Lab 03 notebook: built the CIFAR-10 subset and the data loaders, trained and timed the fine-tuned ResNet-18 and the from-scratch ResNet-18, plotted the learning curves, computed macro F1, collected the misclassified validation images, and saved the fine-tuned weights. |

## 3. Method and results

### Lab Activity

**Data.** We used a subset of CIFAR-10, the lab's fallback dataset: 5 classes (bird, cat, deer, dog, horse), 300 training images and 100 validation images per class, saved in one folder per class. Training images come from the CIFAR-10 training set and validation images from its test set, so the two never overlap. The images are 32x32 pixels and are resized to 224x224 for ResNet-18.

**Data loaders.** Training images get a random resized crop and a random horizontal flip. Validation images are resized to 256 and center-cropped to 224 the same way every time. Both use the ImageNet mean and standard deviation that the pretrained weights expect. Batch size is 32 for training and 64 for validation.

**Models.** Both models are ResNet-18 and use the same data, 8 epochs, Adam and a learning rate of 1e-3. The seed is reset before each model is built.

| Model | What is trained |
| --- | --- |
| Transfer learning | Pretrained ImageNet weights. Only `layer4` and a new `fc` head are trained; the earlier blocks are frozen. |
| From scratch | Random initialization. All layers are trained. |

**Results.** Both models ran on CPU, using the same 1,500 training and 500 validation images.

| Model | Final validation accuracy | Validation macro F1 | Training time |
| --- | --- | --- | --- |
| Transfer learning (ResNet-18, layer4 + fc) | 0.778 | 0.776 | 206 s |
| From scratch (ResNet-18) | 0.352 | 0.321 | 352 s |

Madanglog run (10 classes, T4 GPU). model ran both on GPU
| Model | Final validation accuracy | Validation macro F1 | Training time |
| --- | --- | --- | --- |
| Transfer learning | 0.792 | 0.787 | 58 s |
| From scratch | 0.382 | 0.353 | 85 s |

![Learning curves for both models](learning_curves.png)

**Comparison.** The pretrained model was already at 69% validation accuracy after the first epoch and finished at 78%, while the scratch model only reached 35%, which is not far above the 20% you would get by guessing among 5 classes. The scratch model did not overfit: its training accuracy (36%) stayed level with its validation accuracy (35%), so with only 1,500 images and 8 epochs it simply had not learned much yet. Fine-tuning was also faster, 206 s against 352 s, because the frozen layers need no gradient updates. The pretrained model's validation accuracy sits above its training accuracy (75% in the last epoch) because only the training images are augmented.

**Error analysis.** The transfer-learning model misclassified 111 of the 500 validation images (22%). The cat class was the hardest, with recall of 0.62, and bird was the easiest, with 0.87. Three misclassified images are below. They are all birds because the notebook lists errors in file order and the validation folders are sorted by class, so the first ones it finds are from the bird class.

| Image | True label | Predicted label | Confidence |
| --- | --- | --- | --- |
| `data/val/bird/0001.png` | bird | cat | 0.70 |
| `data/val/bird/0006.png` | bird | cat | 0.72 |
| `data/val/bird/0009.png` | bird | dog | 0.35 |

![Misclassified validation images](misclassified.png)

**One error explained.** `data/val/bird/0001.png` is a head-on close-up of a bird with large forward-facing eyes and a broad face, and the model called it a cat with 0.70 confidence. Our likely cause is two visually similar classes: a face seen from the front is more typical of cat and dog photos than of birds, and at 32x32 pixels, enlarged to 224x224, the beak and feathers are only a few blurry blocks, so the model has little else to go on. We could check this by looking at how many bird images in the validation set are front-facing close-ups and how many of those are misclassified, and by plotting which pixels the model relies on (for example with Grad-CAM) to see whether it focuses on the eyes and face instead of the beak.

### Thesis Topic

Details TBA

## 4. Thesis idea review

Summarize what the lab showed about our ideas in [`TOPIC_BANK.md`](../../TOPIC_BANK.md), and record any decision made.

## 5. Use of AI tools

- Claude Sonnet 5.5 (Anthropic): drafted the notebook code from the lab's listings and the outline of this report.

## 6. Reflection and next steps

### Cabrera, Edrei Ansel N.
| Date | Reflection |
| --- | --- |
| --- | --- |
### Madanglog, John Rev D.
| Date | Reflection |
| --- | --- |
| 12-18-2026 | 	The results from my tests made it clear that accuracy alone is not enough to evaluate a classifier. The transfer-learning model performed better across both validation accuracy and macro F1, but it still misclassified 125 out of 600 validation images. That means a good overall score does not guarantee that every class is being recognized reliably. I also noticed that the model trained from scratch was still improving by the final epoch, so eight epochs may not have been enough to measure its eventual performance. For the next run, I would train it longer and inspect per-class precision and recall, then compare the errors to see which categories are most often confused. |
### Nepomuceno, Julliana P.
| Date | Reflection |
| --- | --- |
| 11-29-2026 | The gap surprised me: the pretrained model reached 78% validation accuracy while the same network trained from scratch stayed at 35%, with the same data and epochs. It also trained faster, because most of its layers were frozen. I had expected the scratch model to overfit, but its training and validation accuracy stayed level, so it was underfitting instead. The error analysis showed me that the images I looked at were not a fair sample: all six were birds, only because the list was sorted by class. I also saved the model into a nested folder by mistake, so next time I will check the printed path before moving on. For our thesis, I want to find out whether our images would be sharper than 32x32 CIFAR photos, since blurry inputs hurt this model. |