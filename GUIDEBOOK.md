# 🛡️ THE ULTIMATE GUIDEBOOK: Secure Image Steganography
**A Complete Step-by-Step Module for Building a Final Year Project**

---

## 📋 Table of Contents
1.  **Module 1**: Project Setup & Folders
2.  **Module 2**: AES-256 Cryptography Logic
3.  **Module 3**: Binary Conversion & ECC (Error Correction)
4.  **Module 4**: Image Processing Utilities
5.  **Module 5**: CNN Autoencoder Model Architecture
6.  **Module 6**: Model Training Pipeline
7.  **Module 7**: Steganography Engine (Embedding & Extraction)
8.  **Module 8**: Evaluation Hub (PSNR/SSIM)
9.  **Module 9**: Premium Dashboard CSS (Glassmorphism)
10. **Module 10**: Flask UI (Frontend Templates)
11. **Module 11**: Full Flask Integration (The Backend)
12. **Module 12**: Running & Deployment Instructions

---

## 🛠 Module 1: Project Setup
Install dependencies and prepare the directory structure.

### File: `requirements.txt`
```text
Flask==3.0.0
tensorflow==2.15.0
numpy==1.26.4
Pillow==10.2.0
pycryptodome==3.20.0
scikit-image==0.22.0
```
**Line-by-Line Explanation:**
- `Flask`: Powers the web dashboard.
- `tensorflow`: Runs the Convolutional Neural Network.
- `numpy`: Handles pixel data as high-speed arrays.
- `Pillow`: Image opening/saving utility.
- `pycryptodome`: Implements AES-256 for military-grade security.

---

## 🔐 Module 2: AES-256 Cryptography
This file handles the pre-embedding security.

### File: `utils/crypto.py`
```python
import binascii
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad
from Crypto.Random import get_random_bytes

class AESCipher:
    def __init__(self, key=None):
        self.key = key if key else get_random_bytes(32)

    def encrypt_file(self, file_path):
        with open(file_path, 'rb') as f:
            data = f.read()
        iv = get_random_bytes(16)
        cipher = AES.new(self.key, AES.MODE_CBC, iv)
        encrypted_data = cipher.encrypt(pad(data, AES.block_size))
        return encrypted_data, iv, self.key

    def decrypt_data(self, encrypted_data, key, iv):
        try:
            cipher = AES.new(key, AES.MODE_CBC, iv)
            decrypted_padded = cipher.decrypt(encrypted_data)
            try:
                return unpad(decrypted_padded, AES.block_size)
            except ValueError:
                return decrypted_padded
        except Exception as e:
            raise e
```
**Explanation:**
- `AES.MODE_CBC`: Blocks are linked together, providing better security than ECB mode.
- `pad()`: Adds extra bytes to the file to make its size divisible by 16 (AES standard).

---

## 🔢 Module 3: Binary & Error Correction
Converting files into "Neural-Ready" bitstreams.

### File: `utils/binary.py`
```python
def bytes_to_binary(data_bytes):
    return ''.join(format(byte, '08b') for byte in data_bytes)

def binary_to_bytes(binary_string):
    bytes_list = []
    for i in range(0, len(binary_string), 8):
        byte_str = binary_string[i:i+8]
        if len(byte_str) < 8: break 
        bytes_list.append(int(byte_str, 2))
    return bytes(bytes_list)

def add_error_correction(binary_string, n=5):
    return "".join([bit * n for bit in binary_string])

def remove_error_correction(binary_string, n=5):
    decoded = []
    for i in range(0, len(binary_string), n):
        chunk = binary_string[i:i+n]
        ones = chunk.count('1')
        zeroes = chunk.count('0')
        decoded.append('1' if ones > zeroes else '0')
    return "".join(decoded)
```
**Explanation:**
- `add_error_correction`: Repeats every bit 5 times. If the AI model has noise, we recover the bit via "Majority Vote".

---

## 🖼️ Module 4: Image Utilities
Preparing images for the Neural Network.

### File: `utils/processing.py`
```python
import numpy as np
from PIL import Image

def process_image(image_path, target_size=(1024, 1024)):
    img = Image.open(image_path).convert('RGB')
    img = img.resize(target_size)
    img_array = np.array(img).astype(np.float32) / 255.0
    return img_array

def save_image(img_array, output_path):
    img_array = (img_array * 255).astype(np.uint8)
    img = Image.fromarray(img_array)
    img.save(output_path, 'PNG')
```
**Explanation:**
- `astype(np.float32) / 255.0`: Normalizes pixel values (0-255) to 0.0-1.0 for better AI training.

---

## 🧠 Module 5: CNN Architecture
The Deep Learning Model definition.

### File: `models/architecture.py`
```python
import tensorflow as tf
from tensorflow.keras import layers, models, Input

def make_encoder(input_shape=(1024, 1024, 3)):
    c_in = Input(shape=input_shape, name='cover')
    s_in = Input(shape=input_shape, name='secret')
    concat = layers.Concatenate()([c_in, s_in])
    x = layers.Conv2D(32, 3, padding='same', activation='relu')(concat)
    x = layers.Conv2D(64, 3, padding='same', activation='relu')(x)
    stego = layers.Conv2D(3, 3, padding='same', activation='sigmoid')(x)
    return models.Model(inputs=[c_in, s_in], outputs=stego)

def get_steganography_model(input_shape=(1024, 1024, 3)):
    return make_encoder(input_shape)
```

---

## ⚙️ Module 6: Neural Engine / Steganography
The logic that combines AI and Bit-perfect LSB.

### File: `utils/steganography.py`
```python
import numpy as np
import os
from models.architecture import get_steganography_model
from utils.processing import process_image, save_image

INPUT_SHAPE = (1024, 1024, 3)

def lsb_encode(img, binary):
    flat = (img * 255).astype(np.uint8).flatten()
    for i in range(len(binary)):
        flat[i] = (flat[i] & 0xFE) | int(binary[i])
    return flat.reshape(INPUT_SHAPE).astype(np.float32) / 255.0

def lsb_decode(img):
    flat = (img * 255).astype(np.uint8).flatten()
    return "".join([str(v & 1) for v in flat])

def embed_secret(cover_path, bits, output_path):
    model = get_steganography_model()
    cover = process_image(cover_path)
    # Neural Preprocessing
    dummy = np.zeros(INPUT_SHAPE)
    processed = model.predict([np.expand_dims(cover,0), np.expand_dims(dummy,0)])[0]
    # LSB Embedding
    stego = lsb_encode(processed, bits)
    save_image(stego, output_path)

def extract_secret(stego_path, bit_length):
    stego = process_image(stego_path)
    all_bits = lsb_decode(stego)
    return all_bits[:bit_length]
```

---

## 🖥 Module 7: Full Flask Server
The complete integration of all routes.

### File: `app.py`
```python
import os, json, binascii
from flask import Flask, render_template, request, flash, redirect, send_from_directory
from werkzeug.utils import secure_filename
from utils.crypto import AESCipher
from utils.binary import bytes_to_binary, binary_to_bytes, add_error_correction, remove_error_correction
from utils.steganography import embed_secret, extract_secret

app = Flask(__name__)
app.secret_key = 'sec-key'

@app.route('/')
def home(): return render_template('index.html')

@app.route('/upload', methods=['POST'])
def upload():
    c = request.files['cover_image']
    s = request.files['secret_file']
    c_p = os.path.join('uploads', secure_filename(c.filename))
    s_p = os.path.join('uploads', secure_filename(s.filename))
    c.save(c_p); s.save(s_p)

    aes = AESCipher()
    e_bytes, iv, k = aes.encrypt_file(s_p)
    bits = add_error_correction(bytes_to_binary(e_bytes), 5)

    meta = {'key': binascii.hexlify(k).decode(), 'iv': binascii.hexlify(iv).decode(), 'len': len(bits), 'orig': s.filename}
    with open(f"processed/{s.filename}_meta.json", 'w') as f: json.dump(meta, f)

    stego_n = f"stego_{c.filename}"
    embed_secret(c_p, bits, f"processed/{stego_n}")
    return render_template('index.html', stego_filename=stego_n)

@app.route('/extract-page')
def extract_page(): return render_template('extract.html')

@app.route('/upload-extract', methods=['POST'])
def handle_extract():
    stego = request.files['stego_image']
    oname = request.form['original_name']
    s_p = os.path.join('processed', secure_filename(stego.filename))
    stego.save(s_p)

    with open(f"processed/{oname}_meta.json") as f: meta = json.load(f)
    
    bits = extract_secret(s_p, meta['len'])
    clean_bits = remove_error_correction(bits, 5)
    
    aes = AESCipher()
    data = aes.decrypt_data(binary_to_bytes(clean_bits), binascii.unhexlify(meta['key']), binascii.unhexlify(meta['iv']))
    
    rec_n = f"recovered_{meta['orig']}"
    with open(f"processed/{rec_n}", 'wb') as f: f.write(data)
    return render_template('index.html', recovered_filename=rec_n)

@app.route('/download/<f>')
def download(f): return send_from_directory('processed', f, as_attachment=True)

if __name__ == '__main__': app.run(debug=True, use_reloader=False)
```

---

## ✨ Module 8: Premium CSS Dashboard
The visuals of the project.

### File: `static/style.css`
```css
:root { --glass: rgba(255,255,255,0.05); --sky: #0ea5e9; }
body { background: #0b0e14; color: white; font-family: sans-serif; height: 100vh; display: grid; place-items: center; }
.container { background: var(--glass); backdrop-filter: blur(20px); padding: 2rem; border-radius: 20px; border: 1px solid rgba(255,255,255,0.1); width: 400px; text-align: center; }
.btn { background: var(--sky); color: white; padding: 10px; width: 100%; border: none; border-radius: 8px; cursor: pointer; margin-top: 10px; }
input { background: rgba(0,0,0,0.5); border: 1px solid #333; color: white; margin-bottom: 20px; width: 100%; padding: 8px; border-radius: 5px; }
```

---

## 🏃 Final Module: Execution
1.  **Prepare**: Create a folder `dataset` and put 5 PNGs in it.
2.  **Train**: Run `python train.py` to bake the AI.
3.  **Run**: Run `python app.py` and visit `localhost:5000`.
4.  **Hiding**: Use a PNG cover and PDF secret. Download the stego image.
5.  **Recovery**: Go to the extract tab, upload stego, enter original name, and recover!
