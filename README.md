# 🌱 Plant Disease Detection System

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-green)](https://fastapi.tiangolo.com/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.20.0-orange)](https://tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

A comprehensive AI-powered plant disease detection system that identifies diseases in crops using state-of-the-art deep learning models. Built with FastAPI, TensorFlow, and featuring both VGG19 and ResNet50V2 architectures for accurate disease classification across 38 different plant conditions.

## 🎯 Overview

This system enables farmers, agricultural experts, and researchers to quickly identify plant diseases by simply uploading photos. The AI models have been trained on extensive datasets to recognize various diseases across multiple plant species, helping in early detection and treatment planning.

## ✨ Key Features

### 🤖 **Advanced AI Models**
- **VGG19 Architecture**: Deep convolutional neural network with 19 layers
- **ResNet50V2 Architecture**: Residual network with skip connections for better gradient flow
- **Dual Model Support**: Automatically selects the best available model
- **High Accuracy**: Trained on augmented datasets for robust performance

### 🌾 **Comprehensive Disease Detection**
- **38 Disease Classes**: Covers major crop diseases and healthy conditions
- **Multi-Species Support**: Apple, Tomato, Potato, Corn, Grape, and more
- **Real-time Classification**: Fast inference with confidence scores
- **Detailed Results**: Formatted disease names and prediction probabilities

### 🖥️ **User-Friendly Interface**
- **Web Application**: Responsive HTML interface with drag-and-drop upload
- **REST API**: Complete FastAPI backend with OpenAPI documentation
- **Cross-Platform**: Works on Windows, macOS, and Linux
- **Mobile Responsive**: Optimized for mobile and tablet devices

### 🔧 **Developer Features**
- **Batch Processing**: Support for multiple image predictions
- **Health Monitoring**: System status and model information endpoints
- **Error Handling**: Comprehensive error messages and validation
- **CORS Support**: Ready for web application integration

## � Supported Plant Diseases

The system can detect **38 different conditions** across multiple plant species:

### 🍎 **Apple**
- Apple Scab
- Black Rot
- Cedar Apple Rust
- Healthy

### 🫐 **Blueberry**
- Healthy

### 🍒 **Cherry**
- Powdery Mildew
- Healthy

### 🌽 **Corn (Maize)**
- Cercospora Leaf Spot (Gray Leaf Spot)
- Common Rust
- Northern Leaf Blight
- Healthy

### 🍇 **Grape**
- Black Rot
- Esca (Black Measles)
- Leaf Blight (Isariopsis Leaf Spot)
- Healthy

### 🍊 **Orange**
- Huanglongbing (Citrus Greening)

### 🍑 **Peach**
- Bacterial Spot
- Healthy

### 🌶️ **Pepper (Bell)**
- Bacterial Spot
- Healthy

### 🥔 **Potato**
- Early Blight
- Late Blight
- Healthy

### 🫐 **Raspberry**
- Healthy

### 🌿 **Soybean**
- Healthy

### 🎃 **Squash**
- Powdery Mildew

### 🍓 **Strawberry**
- Leaf Scorch
- Healthy

### 🍅 **Tomato**
- Bacterial Spot
- Early Blight
- Late Blight
- Leaf Mold
- Septoria Leaf Spot
- Spider Mites (Two-spotted Spider Mite)
- Target Spot
- Yellow Leaf Curl Virus
- Mosaic Virus
- Healthy

## 🛠️ Installation & Setup

### Prerequisites

- **Python**: 3.8 or higher
- **Memory**: Minimum 4GB RAM (8GB recommended)
- **Storage**: At least 1GB free space for models
- **OS**: Windows, macOS, or Linux

### Quick Start

1. **Clone or Download the Repository**
```bash
git clone https://github.com/yourusername/plant-disease-detection.git
cd plant-disease-detection

### Step 2: Install Dependencies

```bash
# Install required packages
pip install -r requirements.txt
```

### Step 3: Ensure Model Files

Make sure you have these files in your project directory:

- One of the model files:
  - `VGG19_best_model.keras` (recommended)
  - `ResNet_best_model.keras` (recommended)
  - `vgg19_plant_disease_model.h5`
  - `resnet50v2_plant_disease_model.h5`
- `class_labels.json` (contains disease class mappings)

## 🚀 Quick Start

### Method 1: Run the FastAPI Server

```bash
# Start the server
python main.py
```

The server will start on `http://localhost:8000`

### Method 2: Run with Uvicorn (Alternative)

```bash
# Start with uvicorn directly
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Access the Application

1. **Web Interface**: Open your browser and go to `http://localhost:8000`
2. **API Documentation**: Go to `http://localhost:8000/docs` for interactive API docs
3. **Health Check**: Visit `http://localhost:8000/health` to check server status

## 📖 API Usage

### 1. Single Image Prediction

```bash
curl -X POST "http://localhost:8000/predict" \
     -H "Content-Type: multipart/form-data" \
     -F "file=@your_plant_image.jpg"
```

### 2. Batch Image Prediction

```bash
curl -X POST "http://localhost:8000/predict-batch" \
     -H "Content-Type: multipart/form-data" \
     -F "files=@image1.jpg" \
     -F "files=@image2.jpg"
```

### 3. Get Model Information

```bash
curl -X GET "http://localhost:8000/model-info"
```

### 4. Get All Disease Classes

```bash
curl -X GET "http://localhost:8000/classes"
```

## 🔧 API Endpoints

| Endpoint         | Method | Description                   |
| ---------------- | ------ | ----------------------------- |
| `/`              | GET    | Web interface                 |
| `/health`        | GET    | Health check                  |
| `/model-info`    | GET    | Model information and stats   |
| `/classes`       | GET    | All disease classes           |
| `/predict`       | POST   | Single image prediction       |
| `/predict-batch` | POST   | Batch image prediction        |
| `/docs`          | GET    | Interactive API documentation |

## 📝 Example Response

```json
{
  "success": true,
  "timestamp": "2024-01-15T10:30:00",
  "filename": "tomato_leaf.jpg",
  "prediction": {
    "disease": "Tomato Early Blight",
    "raw_disease_name": "Tomato___Early_blight",
    "confidence": 0.9245,
    "confidence_percentage": 92.45
  },
  "top_predictions": [
    {
      "disease": "Tomato Early Blight",
      "confidence": 0.9245,
      "confidence_percentage": 92.45
    },
    {
      "disease": "Tomato Late Blight",
      "confidence": 0.0421,
      "confidence_percentage": 4.21
    }
  ],
  "model_used": "VGG19 (VGG19_best_model.keras)"
}
```

## 🧪 Testing the API

### Test with Python

```python
import requests

# Test health endpoint
response = requests.get("http://localhost:8000/health")
print(response.json())

# Test prediction with an image
with open("test_image.jpg", "rb") as f:
    files = {"file": f}
    response = requests.post("http://localhost:8000/predict", files=files)
    print(response.json())
```

### Test with JavaScript (Web)

```javascript
// Test prediction with file upload
const formData = new FormData();
formData.append("file", fileInput.files[0]);

fetch("/predict", {
  method: "POST",
  body: formData,
})
  .then((response) => response.json())
  .then((data) => console.log(data));
```

## 🔧 Configuration

### Environment Variables

You can customize the application using environment variables:

```bash
# Optional: Create a .env file
echo "HOST=0.0.0.0" > .env
echo "PORT=8000" >> .env
echo "DEBUG=false" >> .env
```

### Model Selection

The application automatically loads the first available model in this order:

1. `VGG19_best_model.keras`
2. `ResNet_best_model.keras`
3. `vgg19_plant_disease_model.h5`
4. `resnet50v2_plant_disease_model.h5`

## 📊 Model Architecture

### VGG19 Model

- **Base**: VGG19 pre-trained on ImageNet
- **Custom Layers**:
  - Flatten layer
  - Dense layer (256 units, ReLU)
  - Output layer (38 units, Softmax)
- **Input**: 224×224×3 RGB images
- **Preprocessing**: Normalization (pixel values / 255.0)

### ResNet50V2 Model

- **Base**: ResNet50V2 pre-trained on ImageNet
- **Custom Layers**:
  - GlobalAveragePooling2D
  - Dense layer (256 units, ReLU)
  - Output layer (38 units, Softmax)
- **Input**: 224×224×3 RGB images
- **Preprocessing**: Normalization (pixel values / 255.0)

## 🚀 Deployment

### For Production

1. **Set environment variables**:

```bash
export DEBUG=false
export HOST=0.0.0.0
export PORT=8000
```

2. **Use production ASGI server**:

```bash
pip install gunicorn
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

3. **Use Docker** (optional):

```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### For Cloud Deployment

- **Heroku**: Add `Procfile` with `web: uvicorn main:app --host 0.0.0.0 --port $PORT`
- **AWS/GCP/Azure**: Use the Docker image or install directly on VM
- **Vercel/Netlify**: Use serverless deployment configurations

## 🛠️ Troubleshooting

### Common Issues

1. **Model not loading**:

   - Ensure model files are in the correct directory
   - Check file permissions
   - Verify TensorFlow installation

2. **Memory errors**:

   - Reduce batch size
   - Use smaller images
   - Increase system RAM

3. **Slow predictions**:

   - Use GPU acceleration if available
   - Optimize image preprocessing
   - Consider model quantization

4. **CORS errors**:
   - Check CORS settings in `main.py`
   - Ensure proper headers in requests

### Logs and Debugging

```bash
# Enable debug mode
export DEBUG=true
python main.py

# Check specific logs
python -c "from utils import test_prediction_pipeline; test_prediction_pipeline('VGG19_best_model.keras')"
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- TensorFlow and Keras teams for the deep learning framework
- FastAPI team for the excellent web framework
- Plant pathology researchers for disease classification knowledge
- Open source community for various tools and libraries

## 📞 Support

For issues and questions:

1. Check the troubleshooting section
2. Review the API documentation at `/docs`
3. Create an issue in the repository
4. Check server logs for detailed error messages

---

**Happy Plant Disease Detection! 🌱🔬**
#   C r o p - D i s e a s e  
 