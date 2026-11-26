
# Sign-language-Translator
AI-based Sign Language Recognition System
# SignSpeak AI – Indian Sign Language Recognition System

## 1. Project Overview

SignSpeak AI is an Artificial Intelligence and Machine Learning-based application designed to recognize Indian Sign Language (ISL) alphabet gestures and convert them into readable text and speech.

The system uses computer vision and machine learning techniques to identify hand gestures through a webcam. It aims to reduce communication barriers between people who use sign language and those who do not understand it.

The project supports recognition of English alphabets (A–Z) through Indian Sign Language gestures.

## 2. Objectives

- To develop an AI-based Indian Sign Language recognition system.
- To detect and track hand movements using computer vision.
- To recognize hand gestures corresponding to English alphabets (A–Z).
- To convert recognized gestures into readable text.
- To provide text-to-speech functionality for audio communication.
- To promote accessibility and inclusive communication.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Machine Learning | Gesture classification |
| Support Vector Classifier (SVC) | Alphabet recognition |
| MediaPipe | Hand landmark detection |
| OpenCV | Image processing and webcam access |
| NumPy | Numerical computations |
| Scikit-learn | Model training and evaluation |
| HTML, CSS, JavaScript | Frontend development |
| Text-to-Speech | Converts recognized text into speech |

## 4. System Architecture

The system follows these main processing steps:

1. Webcam captures the user's hand gesture.
2. OpenCV processes the video frames.
3. MediaPipe detects and extracts hand landmarks.
4. The extracted landmarks are converted into numerical features.
5. The trained SVC model predicts the corresponding alphabet.
6. Recognized alphabets are combined to generate text.
7. The text-to-speech feature converts the generated text into audio.

## 5. Machine Learning Model

The project uses a Support Vector Classifier (SVC) with an RBF (Radial Basis Function) kernel.

MediaPipe extracts 21 hand landmarks, with each landmark containing three coordinates (X, Y and Z), resulting in 63 coordinates per hand. The project's model uses 126-dimensional hand-landmark features.

The model is trained to classify 26 Indian Sign Language alphabet classes (A–Z).

### Dataset Details

The project uses the RealSign ISL dataset.

| Dataset | Number of Samples |
|---|---:|
| Training | 16,138 |
| Validation | 2,179 |
| Testing | 4,052 |
| Total | 22,369 |

## 6. Model Performance

The trained model achieved the following performance on the held-out test dataset:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 90.55% |
| Macro Precision | 92.28% |
| Macro Recall | 90.52% |
| Macro F1-Score | 89.68% |
| Weighted F1-Score | 90.37% |

**Note:** These are the repository's reported test-set evaluation results. Live webcam performance may vary depending on lighting, hand positioning and background conditions.

## 7. Key Features

- Real-time hand gesture detection.
- Indian Sign Language alphabet recognition (A–Z).
- MediaPipe-based hand landmark extraction.
- Machine learning-based gesture classification.
- Conversion of recognized gestures into text.
- Text-to-speech functionality.
- Translation history management.
- Low-confidence prediction handling.

## 8. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/arpita1505/SignSpeak-AI.git
```

### Step 2: Navigate to the Project Directory

```bash
cd SignSpeak-AI
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

Follow the backend and frontend startup instructions provided in the repository.

The application requires webcam access for real-time gesture recognition.

## 9. Expected Outputs

The application provides the following outputs:

1. Detection of hand landmarks through a webcam.
2. Recognition of individual ISL alphabet gestures.
3. Display of predicted alphabet characters.
4. Generation of text from recognized gestures.
5. Audio output through text-to-speech.
6. Model evaluation results and confusion matrix.

## 10. Applications

- Communication assistance for people with hearing or speech disabilities.
- Educational applications for learning Indian Sign Language.
- Accessibility-focused software solutions.
- Human-computer interaction.
- Assistive technology development.

## 11. Limitations

- The model primarily focuses on isolated alphabet gestures.
- Recognition performance may vary with lighting conditions.
- Hand occlusion and incorrect positioning can affect predictions.
- Similar-looking hand gestures may sometimes be misclassified.
- Continuous sign-language sentence translation is outside the current implementation scope.

## 12. Future Enhancements

- Extend recognition beyond alphabets to complete words and sentences.
- Improve recognition accuracy using larger and more diverse datasets.
- Add support for facial expressions and body gestures.
- Develop an Android and iOS application.
- Support multiple regional sign languages.
- Improve real-time recognition under different lighting conditions.

## 13. Conclusion

SignSpeak AI demonstrates the use of Artificial Intelligence, Machine Learning and Computer Vision for Indian Sign Language alphabet recognition.

By combining MediaPipe hand landmark detection with an SVC classification model, the system recognizes hand gestures and converts them into readable text and speech.

The project achieved a test accuracy of 90.55%, demonstrating the potential of machine learning-based assistive technologies in improving communication accessibility.

## 14. Repository

**GitHub:** https://github.com/arpita1505/SignSpeak-AI

---

*SignSpeak AI – Making Communication More Accessible Through Artificial Intelligence.*
