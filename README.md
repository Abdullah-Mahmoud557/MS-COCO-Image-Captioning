# MS-COCO Image Captioning (CNN + GRU)

An image-captioning model that describes a photo in one sentence. A pretrained **ResNet50** extracts image features and a **GRU** decoder writes the caption word by word. Built with TensorFlow/Keras as a two-person course project.

📓 **Full notebook (code + outputs):** [Kaggle: amlProject](https://www.kaggle.com/code/hooka77/amlproject)

## Pipeline
1. **Data:** 20,000 images from MS-COCO train2014, with 5 human captions each (100,050 image–caption pairs)
2. **Preprocessing:** lower-casing and punctuation removal, `<start>`/`<end>` tokens, a 13,347-word vocabulary, padding to 50 tokens
3. **Features:** ResNet50 (ImageNet weights, classifier removed) turns each image into a 2048-d vector, extracted once and cached to disk
4. **Model (12M parameters):**
   - Encoder: Dense(256) + BatchNorm projecting the image vector
   - Decoder: Embedding(256) → GRU(512) → Dropout(0.4) → Dense(vocab); the image embedding is fed as the first time step
5. **Training:** masked cross-entropy (padding ignored), Adam (lr 1e-3, gradient clipping), early stopping, LR-on-plateau, 20 epochs on a Kaggle T4 GPU

## Results
- Validation loss fell from **3.06 to 1.72** over 20 epochs (−44%) without overfitting
- Corpus BLEU on 500 images with greedy decoding: BLEU-1 0.093, BLEU-4 0.021

## Known issue and next steps
The BLEU scores are low because of the **inference code**, not training: the greedy decoder feeds only the most recent word at each step, so the GRU never sees the caption generated so far, and the reference captions still contain `<start>`/`<end>` tokens during scoring. Planned fixes:
- Decode with the full prefix (or carry the GRU state between steps)
- Strip special tokens before scoring
- Add beam search and re-evaluate

## Stack
Python · TensorFlow / Keras · NumPy · NLTK · Matplotlib · Kaggle (T4 GPU)
