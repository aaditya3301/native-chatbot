# Offline NCERT RAG Chatbot

A high-performance, privacy-centric mobile application designed to provide offline AI assistance for NCERT Maths & Science (Classes 6-8). Built with React Native, this project leverages on-device Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) to deliver accurate, context-aware answers without requiring an internet connection.

## 🚀 Features

- **100% Offline Capability:** Performs all inference locally on the device. No data leaves the phone.
- **On-Device RAG:** Retrieves relevant context from indexed NCERT textbooks using vector embeddings before answering.
- **Optimized AI Models:**
  - **LLM:** Qwen2.5-0.5B-Instruct (Quantized GGUF) for efficient text generation.
  - **Embeddings:** all-MiniLM-L6-v2 (ONNX) for semantic search.
- **Custom Tokenization:** Implements a lightweight WordPiece tokenizer in TypeScript for the embedding model.
- **Cross-Platform Architecture:** Built on React Native, currently optimized for Android.

## 🛠️ Tech Stack

- **Frontend:** React Native (0.82+), TypeScript
- **LLM Inference:** `llama.rn` (Bindings for llama.cpp)
- **Vector Embeddings:** `onnxruntime-react-native`
- **Preprocessing Pipeline:** Python, LangChain, FAISS (for initial data chunking)
- **Build System:** Gradle 8.13 (Android)

## 📂 Project Structure

```
offline-cb/
├── app/                        # React Native Application
│   ├── android/                # Android native code & build config
│   │   └── app/src/main/assets # CRITICAL: Stores models (.gguf, .onnx) and data (.json)
│   ├── src/
│   │   ├── services/           # ChatService.ts (RAG logic, Inference)
│   │   └── App.tsx             # UI Components
│   └── package.json
├── preprocessing/              # Python scripts for data preparation
│   ├── preprocess_and_index.py # Converts PDFs to JSON/Embeddings
│   └── requirements.txt
├── books/                      # Raw PDF Data (NCERT Textbooks)
└── README.md
```

## ⚙️ Setup & Installation

### 1. Prerequisites
- **Node.js** (v18+) & **npm**
- **Python** (v3.10+)
- **Android Studio** (with Android SDK, NDK, and CMake)
- **Java JDK 17**

### 2. Data Preprocessing (Python)
Before building the app, you must convert your PDF textbooks into a format the app can understand.

1.  Place your NCERT PDF files in the `books/` directory.
2.  Install Python dependencies:
    ```bash
    cd preprocessing
    pip install -r requirements.txt
    ```
3.  Run the indexer script:
    ```bash
    python preprocess_and_index.py
    ```
    *This generates `app_data.json` containing text chunks and pre-computed embeddings.*

### 3. Model Acquisition
You need to download the specific AI models required for the app.

1.  **LLM (Text Generation):**
    - Download **Qwen2.5-0.5B-Instruct-GGUF** (specifically the `q4_k_m.gguf` quantization).
    - Rename it to `qwen2.5-0.5b-instruct-q4_k_m.gguf`.
2.  **Embedding Model (Vector Search):**
    - Download **all-MiniLM-L6-v2** in ONNX format.
    - Ensure you also have the `vocab.txt` for the tokenizer.
    - Rename the model to `model.onnx`.

### 4. Asset Placement
Move the generated data and downloaded models to the Android assets folder so they are bundled with the APK.

**Destination:** `app/android/app/src/main/assets/`

- `qwen2.5-0.5b-instruct-q4_k_m.gguf`
- `model.onnx`
- `vocab.txt`
- `indices/app_data.json` (Generated from Step 2)

### 5. Building the App
1.  Navigate to the app directory:
    ```bash
    cd app
    ```
2.  Install Node dependencies:
    ```bash
    npm install
    ```
3.  Run on Android Device:
    *Ensure your Android device is connected via USB with USB Debugging enabled.*
    ```bash
    npx react-native run-android
    ```

## 📱 Usage

1.  Launch the **NCERT Chatbot** app on your device.
2.  Wait for the initialization (loading models into memory).
3.  Type a question related to Class 6-8 Maths or Science (e.g., *"What is photosynthesis?"*).
4.  The app will:
    - Convert your question to a vector.
    - Find the most relevant paragraphs from the textbooks.
    - Generate a concise answer using the LLM.

## 🔧 Troubleshooting

- **Build Failed (Out of Storage):** The models are large (~600MB). Ensure your Android device has at least 2GB of free space.
- **Gradle Errors:** Run `cd android && ./gradlew clean` to reset the build cache.
- **Slow Inference:** Performance depends on the device's RAM and CPU. The 0.5B model is optimized for mid-range devices.

## 📄 License
[MIT License](LICENSE)
