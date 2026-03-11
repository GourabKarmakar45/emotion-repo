# Codex 2.0 - Emotion-Aware Study Assistant

## AI/ML Track Hackathon Pitch

---

## 🎯 Problem Statement

Traditional e-learning platforms treat all students identically, ignoring their emotional state during learning. Students experiencing confusion, frustration, or disengagement receive the same content regardless of their needs.

---

## 💡 Our Solution

**Emotion-Aware Study Assistant** - An intelligent learning platform that uses **real-time facial emotion detection** to adapt the learning experience based on the student's emotional state.

### Core Features:
1. **Real-time Emotion Detection** - Uses webcam + face-api.js to detect emotions (Happy, Focused, Neutral, Confused, Sad, Angry)
2. **Adaptive Break Recommendations** - Automatically suggests breaks when confusion or fatigue is detected
3. **Personalized Analytics** - Tracks emotional patterns to help students understand their optimal learning conditions
4. **Gamification** - XP system, achievements, and quiz scoring to maintain engagement

---

## 🤖 AI/ML Technical Implementation

### Emotion Detection Model
- **Library**: face-api.js (TensorFlow.js based)
- **Model**: TinyFaceDetector + FaceExpressionNet
- **Detection**: ~2fps with 7 emotion classifications
- **Processing**: Client-side (privacy-preserving, no video upload)

### Emotion Mapping
| Raw Detection | Mapped State | System Action |
|--------------|--------------|---------------|
| happy | Happy | Continue learning |
| surprise | Focused | Optimal learning state |
| neutral | Neutral | Monitor closely |
| fear/confuse | Confused | Offer help/simplify |
| sad | Sad | Suggest break |
| angry/disgust | Angry | Prompt break |

### Data-Driven Insights
- Focus score calculation based on positive emotion percentage
- Emotion history tracking for pattern analysis
- Study time optimization recommendations

---

## 🏆 Why Top 3 material?

### 1. **Innovative AI Application**
- Not just another chatbot or CRUD app
- Real computer vision + real-time inference
- Practical application of emotion AI in education

### 2. **Technical Depth**
- Client-side ML (TensorFlow.js) - demonstrates understanding of edge AI
- Express.js backend with JWT authentication
- React + modern hooks architecture

### 3. **Measurable Impact**
- Focus score metrics
- Quiz performance tracking
- Emotion pattern visualization

### 4. **User-Centric Design**
- Beautiful gradient UI (purple/pink theme)
- Smooth transitions and feedback
- Accessible webcam controls

### 5. **Scalability Potential**
- Cloud model hosting options
- Multi-subject support
- Teacher dashboard for classroom analytics

---

## 📊 Demo Credentials

- **Email**: emma@example.com
- **Password**: password123

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, face-api.js |
| Backend | Express.js, JWT |
| Database | In-memory (demo) |
| Auth | Email/Password + GitHub OAuth |
| ML | TensorFlow.js (TinyFaceDetector) |

---

## 👥 Team Codex 2.0

*Building the future of emotionally-aware education*

---

## 🔮 Future Enhancements (for judges)

1. **AI Tutor Integration** - ChatGPT-powered help during confusion detection
2. **Learning Style Adaptation** - Adjust content format based on emotion patterns
3. **Peer Comparison** - Anonymous benchmark against similar students
4. **Parent/Teacher Dashboard** - Emotion analytics for educators
5. **Mobile Support** - React Native port for iOS/Android

