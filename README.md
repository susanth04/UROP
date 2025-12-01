# RAG-CNN Framework for Automated Medical Diagnosis

**UROP Project ID:** UROP_2022_25143_01  
**Supervisor:** Ms. Ruelia Saha - CSE Department, SRM University AP

An AI-assisted medical diagnostic platform that combines **Convolutional Neural Networks (CNN)** with **Retrieval-Augmented Generation (RAG)** for brain MRI analysis.

## 🎯 Overview

This system integrates:
- **VGG16 CNN**: Analyzes brain MRI images to detect tumors with 86.27% accuracy
- **FAISS Vector Database**: Multimodal retrieval combining CNN embeddings with text queries
- **Gemini API**: Generates comprehensive diagnostic reports with evidence-based insights
- **Streamlit Interface**: Interactive web app for MRI analysis and knowledge base chat

### Key Features (per UROP Spec)
- CNN output embeddings directly integrated into RAG retrieval pipeline
- Multimodal search combining text queries with CNN visual embeddings
- FAISS vector database for efficient medical literature retrieval
- Conversational chatbot limited to uploaded document knowledge

## 📁 Project Structure

```
RAG-STUFF/
├── app.py                 # Streamlit web interface
├── config.py              # Configuration settings
├── cnn_model.py           # VGG16-based CNN for tumor detection
├── rag_module.py          # FAISS vector database with multimodal search
├── report_generator.py    # Gemini API integration for report generation
├── main_pipeline.py       # Integrated RAG-CNN diagnostic system
├── train_cnn.py           # CNN training module (local)
├── download_dataset.py    # Dataset download utility
├── requirements.txt       # Python dependencies
├── .env.example           # Example environment file
├── RAG_CNN_Training_Colab.ipynb  # Google Colab training notebook
└── README.md              # This file
```

## 🚀 Quick Start

### 1. Clone and Setup Virtual Environment

```bash
git clone <your-repo-url>
cd RAG-STUFF

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Set Up API Key

Copy the example env file and add your Gemini API key:

```bash
cp .env.example .env
```

Edit `.env` and add your key:
```
GOOGLE_API_KEY=your_gemini_api_key_here
```

Get your API key from: https://makersuite.google.com/app/apikey

### 3. Train the CNN Model (Google Colab Recommended)

1. Upload `RAG_CNN_Training_Colab.ipynb` to Google Colab
2. Enable GPU: Runtime → Change runtime type → T4 GPU
3. Run all cells to train the model
4. Download `brain_tumor_cnn.pth` and place in `models/` folder

### 4. Run the Application

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

## 🧠 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    User Interface (Streamlit)                │
├─────────────────────────────────────────────────────────────┤
│  MRI Analysis Page          │  Knowledge Base Chatbot       │
│  - Upload MRI image         │  - Upload PDFs                │
│  - CNN tumor detection      │  - Chat with documents        │
│  - Generate report          │  - MRI analysis in chat       │
├─────────────────────────────────────────────────────────────┤
│                   RAG-CNN Pipeline                           │
│  ┌──────────┐   ┌──────────┐   ┌──────────────────┐        │
│  │ VGG16    │──▶│ FAISS    │──▶│ Gemini API       │        │
│  │ CNN      │   │ RAG      │   │ Report Generator │        │
│  │          │   │          │   │                  │        │
│  │ Tumor    │   │ Multimodal│  │ Comprehensive    │        │
│  │ Detection│   │ Search   │   │ Medical Report   │        │
│  └──────────┘   └──────────┘   └──────────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 📊 Model Performance

- **Architecture**: VGG16 with custom classifier
- **Validation Accuracy**: 86.27%
- **Classes**: Tumor Detected, No Tumor
- **Training**: 10 epochs on Brain Tumor MRI Dataset

## 🔧 Configuration

Edit `config.py` to customize:
- Model paths
- Embedding dimensions
- API settings
- Vector database parameters

## 📝 Usage

### MRI Analysis
1. Go to "🧠 MRI Analysis" page
2. Upload a brain MRI image
3. Click "Analyze MRI"
4. View CNN prediction and generated report

### Knowledge Base Chat
1. Go to "📚 Knowledge Base" page
2. Upload medical PDFs (optional)
3. Upload MRI for analysis (optional)
4. Chat naturally about medical topics

## 👥 Team Members

- **Anuj Kumar Potnuru** – AP22110010165
- **Potnuru Kranthi** – AP22110010146
- **Charan Sai** – AP22110010322
- **B. Sai Kiran** – AP22110010870

## 📄 License

This project is for educational purposes as part of UROP research.

## ⚠️ Disclaimer

This system is for educational and research purposes only. It is NOT intended for actual medical diagnosis. Always consult qualified healthcare professionals for medical advice.
