# પાક ડૉક્ટર (Pak Doctor)

A Gujarati, voice-first crop disease advisor for castor (એરંડા) farmers in North Gujarat.

Take a photo of the leaf, or speak the symptoms in Gujarati, and it answers in Gujarati with the
likely disease, how confident it is, and what to do, cheapest step first. It runs entirely in the
browser: the model is a 6.1 MB ONNX file, no server and no API.

When it is not confident it does not guess. It says "ખાતરી નથી" (not sure), says what to photograph
or describe next, and shows only its nearest guess with the confidence attached.

## Model

- MobileNetV3-Small, ImageNet-pretrained, fine-tuned on the Castor Leaf Disease Dataset (North Gujarat, India),
  Mendeley Data doi 10.17632/66ksdrcg9g (CC-BY-4.0), 982 usable field images, 3 classes.
- Split by near-duplicate cluster (117 duplicate pairs found), not at random: 680 train / 151 val / 151 test.
- Held-out test: accuracy 0.841, macro F1 0.822, ECE 0.099. 13 ms per image on one CPU core.
- 8-bit quantisation was tried and rejected: accuracy fell to 0.344.

## Honest limits

- One crop, three classes, 982 images. This is a working baseline, not a field-ready product.
- The 94.7% figure from image + symptom text uses sentences generated from the true label, so it is an
  upper bound on a condition that never happens in the field. Photo-only 84.1% is the real number.
- A wrong symptom description drops accuracy to 24.5%. Speech recognition errors are the open risk.
- Pesticide steps give typical rates only. Always read the label or confirm with the local KVK.

## Run it locally

```
python3 -m http.server 8000
# open http://localhost:8000
```

Linux only. No build step, no dependencies to install.
