# 🎧 Sound Recognition using TensorFlow

This project demonstrates how a computer can **recognize sounds** by analyzing their frequency patterns.  
We generate synthetic **low** and **high** frequency tones, convert them into **spectrograms**, and train a simple **Convolutional Neural Network (CNN)** to classify them.

It’s a beginner-friendly project that covers the full pipeline — from **data generation** to **feature extraction**, **model training**, and **evaluation**.

---

## 🚀 Features

- 🌀 **Synthetic Audio Generation:** Create clean sine-wave tones (low and high pitch) without any external dataset.  
- 🔊 **Audio Feature Extraction:** Convert sounds into visual forms such as:
  - Linear Log-Spectrogram  
  - Mel-Spectrogram (FBANK)  
  - MFCC (Mel-Frequency Cepstral Coefficients)
- 🧠 **Model Training:** Train a lightweight CNN to distinguish low vs high tones.
- 📈 **Visualization:** Plot spectrograms, training curves, and confusion matrices.
- ⚙️ **Extendable:** Can easily be expanded to real-world sound or speech recognition.

---

## 🗂️ Project Structure

```
sound_recognition_project/
│
├── notebooks/
│   ├── 01_Synthetic_Audio_Generation.ipynb
│   ├── 02_Spectrogram_Mel_MFCC_Comparison.ipynb
│   ├── 03_Sound_Recognition_CNN.ipynb
│   ├── 04_MFCC_SVM_vs_CNN_Comparison.ipynb
│   └── Sound_Recognition_Project_with_Model.ipynb  ← (main file)
│
├── src/
│   └── Data_Preprocessing_Utilities.py  ← helper functions (optional)
│
├── data/
│   └── generated_audio/  ← auto-generated tones (optional)
│
├── README.md
└── requirements.txt
```

---

## 🧠 How It Works

1. **Generate Data:** Create two classes of audio — low and high tones — with slight random noise and variation.  
2. **Convert to Spectrograms:** Use STFT (Short-Time Fourier Transform) to turn audio into images that show frequency over time.  
3. **Train CNN:** Feed these spectrogram “images” into a Convolutional Neural Network to learn visual differences between low and high frequencies.  
4. **Evaluate:** Measure accuracy on test data and visualize the model’s predictions.

---

## 🖼️ Example Output

- **Spectrogram Visualization:**  
  Low tones → bright energy at the bottom (low frequencies).  
  High tones → energy near the top (high frequencies).

- **Training Curves:**  
  Smooth accuracy/loss improvement over epochs.

- **Confusion Matrix:**  
  Displays correct and incorrect predictions for low/high tones.

---

## 🧩 Technologies Used

| Category | Library |
|-----------|----------|
| Data Generation | NumPy |
| Audio Processing | TensorFlow (tf.signal), Librosa |
| Machine Learning | TensorFlow / Keras |
| Evaluation | scikit-learn |
| Visualization | Matplotlib |

---

## ⚙️ Installation & Usage

### 1️⃣ Clone or download this project:
```bash
git clone https://github.com/vasudha30/sound-recognition-tensorflow.git
cd sound-recognition-tensorflow
```

### 2️⃣ Install required libraries:
```bash
pip install -r requirements.txt
```

### 3️⃣ Run the notebook:
Open in **Jupyter Notebook** or **Google Colab**:
```bash
jupyter notebook notebooks/Sound_Recognition_Project_with_Model.ipynb
```

Or upload to [Google Colab](https://colab.research.google.com/) directly.

---

## 🧮 Next Steps

- Replace synthetic tones with **real-world sounds** (speech, instruments, etc.).  
- Try **Mel-spectrograms** or **MFCCs** as CNN input.  
- Add **data augmentation** (time masking, pitch shift).  
- Experiment with **LSTM or Transformer models** for temporal learning.

---

## 📚 References

- TensorFlow Audio Ops: [https://www.tensorflow.org/api_docs/python/tf/signal](https://www.tensorflow.org/api_docs/python/tf/signal)  
- Librosa Documentation: [https://librosa.org/doc/latest/](https://librosa.org/doc/latest/)  
- MFCC explanation: [https://en.wikipedia.org/wiki/Mel-frequency_cepstrum](https://en.wikipedia.org/wiki/Mel-frequency_cepstrum)

---

## 🏁 Author

**Vasudha Thorat**  
*AI Enthusiast | Data Analyst | Machine Learning Practitioner*  
📧 vasudhat30@gmail.com 
💼 http://www.linkedin.com/in/vasudha-thorat-4a6010176
