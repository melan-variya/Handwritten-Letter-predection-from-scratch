# Handwritten Letter Prediction

A web-based application that recognizes and predicts handwritten letters (A-Z, a-z, 0-9) using a deep neural network. Draw letters on a canvas and get real-time predictions from a trained neural network model.

## Features

- 🎨 **Interactive Canvas Interface** - Draw handwritten letters directly on the web canvas
- 🧠 **Deep Neural Network** - 3-layer dense neural network with ReLU and Softmax activations
- 📊 **62 Character Support** - Predicts uppercase letters (A-Z), lowercase letters (a-z), and digits (0-9)
- ⚡ **Real-time Predictions** - Instant feedback on drawn characters
- 🐳 **Docker Support** - Easily containerized for deployment
- 🔌 **REST API** - Simple API endpoints for integrations

## Technology Stack

- **Backend**: Flask (Python)
- **Frontend**: HTML5 Canvas, JavaScript
- **Machine Learning**: NumPy (custom neural network implementation)
- **Image Processing**: PIL/Pillow
- **Server**: Gunicorn
- **Containerization**: Docker
- **CORS Support**: Flask-CORS

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- (Optional) Docker for containerized deployment

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/melan-variya/Handwritten-letter-prediction-from-scratch.git
   cd Handwritten-Letter-Prediction
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Ensure model files are present**
   - The application requires `model(2).npz` - the pre-trained neural network weights
   - Ensure `emnist-byclass-mapping.txt` is present for character mapping

## Usage

### Local Development

1. **Run the Flask application**
   ```bash
   python app.py
   ```

2. **Open in browser**
   - Navigate to `http://localhost:5000`
   - Draw a letter on the canvas
   - Click predict to see the recognized character


## API Endpoints


### POST `/api/predict`
Submits a canvas drawing for prediction.

**Request:**
```json
{
  "image": "data:image/png;base64,<base64-encoded-image>"
}
```

**Response:**
```json
{
  "message": "POST request received and processed",
  "received_data": "A",
  "status": "success"
}
```

### GET `/`
Serves the main canvas interface.

## Project Structure

```
Handwritten-Letter-Prediction/
├── app.py                          # Flask application with neural network
├── Dockerfile                      # Docker configuration for containerization
├── requirements.txt                # Python dependencies
├── README.md                       # Project documentation (this file)
├── .gitignore                      # Git ignore file for version control
├── model(2).npz                    # Pre-trained neural network weights
├── emnist-byclass-mapping.txt      # Character to class mapping for EMNIST dataset
├── handwrittentodigital.ipynb      # Jupyter notebook for model training & experimentation
└── templates/
    └── canva.html                  # Interactive drawing canvas UI
```

## Model Architecture

The application uses a custom 3-layer fully connected neural network:

1. **Input Layer**: 784 neurons (28×28 pixel flattened image)
2. **Hidden Layer 1**: 256 neurons with ReLU activation
3. **Hidden Layer 2**: 128 neurons with ReLU activation
4. **Output Layer**: 62 neurons with Softmax activation (one for each character: A-Z, a-z, 0-9)

## Model Performance & Metrics

| Metric | Value |
|--------|-------|
| **Test Accuracy** | 82.99014336917563 % |
| **Dataset** | EMNIST (Extended MNIST) |
| **Training Samples** | 446,400 |
| **Test Samples** | 111,600 |
| **Supported Characters** | 62 (A-Z, a-z, 0-9) |
| **Loss Function** | Cross-Entropy |
| **Optimizer** | Backpropagation |



### Processing Pipeline

1. **Image Capture**: Canvas drawing is captured as a PNG image
2. **Preprocessing**:
   - Convert to grayscale
   - Resize to 28×28 pixels
   - Normalize pixel values to [0, 1] range
   - Flatten to 784-dimensional vector
3. **Forward Pass**: Input passes through all 3 layers with activations
4. **Prediction**: Softmax output determines the most probable character
5. **Character Mapping**: Predicted class index is mapped to actual character using EMNIST encoding

### Model Training

The model was trained on the EMNIST dataset (Extended MNIST) with support for letters and digits. Training details are available in the `handwrittentodigital.ipynb` Jupyter notebook.

#### Training Your Own Model

To train or retrain the model:

1. **Option 1: Local Jupyter Notebook**
   ```bash
   jupyter notebook handwrittentodigital.ipynb
   ```

2. **Option 2: Google Colab** (Recommended for faster training with GPU)
   - Open the notebook file in your local environment
   - Upload to Google Colab for GPU-accelerated training
   - Download the trained model weights as `model(2).npz`
   - Replace the existing model file in the project

3. **After Training**:
   - Save weights using NumPy: `np.savez('model(2).npz', layer1_w=..., layer1_b=..., ...)`
   - Update the model file in this repository
   - Test predictions to verify the new model works correctly

## Model Files

- **model(2).npz**: Contains pre-trained weights and biases for all three layers
- **emnist-byclass-mapping.txt**: Maps numeric class indices (0-61) to ASCII characters

## Drawing Tips

- Use a steady hand for better accuracy
- Ensure the letter fills a reasonable portion of the canvas
- Clear and bold strokes work best
- Single character per prediction

## Browser Compatibility

- Chrome/Chromium (Recommended)
- Firefox
- Safari
- Edge


## Future Enhancements

- [ ] Support for multi-character sequences
- [ ] Confidence scores for predictions
- [ ] Model retraining capability
- [ ] Multiple model support
- [ ] Batch prediction API
- [ ] Real-time accuracy metrics

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## Acknowledgments

- EMNIST Dataset by NIST
- Flask framework and community
- NumPy for numerical computing

---

**For more information or support, please open an issue in the repository.**
