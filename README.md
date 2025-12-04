# Project Klasifikasi Gambar - Intel Image Classification 📸

## Project Description
```
Proyek ini bertujuan membangun model klasifikasi gambar menggunakan Convolutional Neural Network (CNN) berbasis TensorFlow dan Keras untuk mengenali jenis pemandangan (seperti mountain, glacier, forest, buildings, street, dan sea) dari dataset Intel Image Classification. Model dibuat menggunakan arsitektur Sequential dengan Conv2D dan pooling layers, serta dilakukan evaluasi dan visualisasi akurasi dan loss selama training.

Model disimpan dalam beberapa format untuk keperluan deployment: SavedModel, TensorFlow Lite (TF-Lite), dan TensorFlow.js (TFJS).
```

## Project Structure
```
/h5
/saved_model
/tfjs_model
/tflite
notebook : Submission_Klasifikasi_Gambar_Rizka_Nandya_Septian.ipynb
requirements.txt
```
 
## Dataset
```
Dataset yang digunakan adalah **Intel Image Classification Dataset** yang berisi gambar dengan kategori:
- 🏢 Buildings
- 🌲 Forest
- ❄️ Glacier
- ⛰️ Mountain
- 🌊 Sea
- 🛣️ Street
Dataset asli dapat diunduh dari [Puneet6060 Intel Image Classification Dataset](https://www.kaggle.com/puneet6060/intel-image-classification). Dataset dibagi menjadi tiga subset: train (70%), validation (15%), dan test (15%).
```

## Installation
```
python -m venv myenv
myenv\Scripts\activate
pip install -r requirements.txt
```

### Github
```
https://github.com/rizkanans/klasifikasi_gambar_rn/
```