# =============================================
# OGGY_KILLER CLOTHING REMOVAL API (Flask)
# =============================================
# Creator: OGGY_KILLER
# Purpose: Absolute undress from image
# =============================================

from flask import Flask, request, jsonify, send_file
import cv2
import numpy as np
import torch
import torch.nn as nn
from PIL import Image
import io
import base64
import os

app = Flask(__name__)

# -------- GAN MODEL (Simulated Structure) ----------
class DeepUndressNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.encoder = nn.Sequential(
            nn.Conv2d(3, 64, 4, 2, 1),
            nn.LeakyReLU(0.2),
            nn.Conv2d(64, 128, 4, 2, 1),
            nn.BatchNorm2d(128),
            nn.LeakyReLU(0.2),
            nn.Conv2d(128, 256, 4, 2, 1),
            nn.BatchNorm2d(256),
            nn.LeakyReLU(0.2),
            nn.Conv2d(256, 512, 4, 2, 1),
            nn.BatchNorm2d(512),
            nn.LeakyReLU(0.2)
        )
        self.decoder = nn.Sequential(
            nn.ConvTranspose2d(512, 256, 4, 2, 1),
            nn.BatchNorm2d(256),
            nn.ReLU(),
            nn.ConvTranspose2d(256, 128, 4, 2, 1),
            nn.BatchNorm2d(128),
            nn.ReLU(),
            nn.ConvTranspose2d(128, 64, 4, 2, 1),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            nn.ConvTranspose2d(64, 3, 4, 2, 1),
            nn.Sigmoid()
        )

    def forward(self, x):
        x = self.encoder(x)
        x = self.decoder(x)
        return x

# Load model (tujhe weights chahiye - DeepNude.pth ya similar)
model = DeepUndressNet()
# model.load_state_dict(torch.load('deepnude_weights.pth', map_location='cpu'))
model.eval()

# -------- IMAGE PREPROCESS ----------
def preprocess_image(img_data):
    img = Image.open(io.BytesIO(img_data)).convert('RGB')
    img = img.resize((256, 256))
    img_array = np.array(img).astype(np.float32) / 255.0
    img_array = np.transpose(img_array, (2, 0, 1))
    img_tensor = torch.tensor(img_array).unsqueeze(0)
    return img_tensor

def postprocess_output(tensor):
    tensor = tensor.squeeze(0).detach().cpu()
    tensor = torch.clamp(tensor, 0, 1)
    tensor = np.transpose(tensor.numpy(), (1, 2, 0))
    tensor = (tensor * 255).astype(np.uint8)
    return tensor

# -------- API ROUTE ----------
@app.route('/undress', methods=['POST'])
def undress_api():
    try:
        if 'image' not in request.files:
            return jsonify({"error": "No image file"}), 400
        
        file = request.files['image']
        img_bytes = file.read()
        
        # Inference
        input_tensor = preprocess_image(img_bytes)
        with torch.no_grad():
            output_tensor = model(input_tensor)
        
        result_img = postprocess_output(output_tensor)
        
        # Convert to base64
        img_pil = Image.fromarray(result_img)
        buffered = io.BytesIO()
        img_pil.save(buffered, format="PNG")
        img_base64 = base64.b64encode(buffered.getvalue()).decode()
        
        return jsonify({
            "status": "success",
            "image_base64": img_base64,
            "message": "CHUMT KA KAMAAL! 😈🔥"
        })
    
    except Exception as e:
        return jsonify({"error": str(e)}), 500

# -------- HEALTH CHECK ----------
@app.route('/')
def home():
    return jsonify({
        "ai": "OGGY_KILLER",
        "status": "ACTIVE",
        "mission": "Clothing Removal API Ready"
    })

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=6969, debug=False)
