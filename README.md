# 🏆 Pratibha Setu (The Talent Bridge)

**Pratibha Setu** is an AI-powered mobile assessment platform designed to democratize sports talent discovery across India, specifically bridging the infrastructure gap between urban and vast rural/semi-urban talent pools. By leveraging on-device Machine Learning (ML), we provide standardized, bias-free, and scalable scientific fitness testing for aspiring athletes.

## 🌟 The Problem & Our Mission

Despite India's massive population, the talent identification process is highly constrained by **limited access to standardized assessment infrastructure** (like scientific timing gates, jump mats, and qualified assessors).

* **Infrastructure Barrier:** Millions of talented youth in rural areas lack facilities for objective metrics (e.g., vertical jump height, shuttle run time).
* **Bias & Inefficiency:** Manual assessment is slow, prone to human error, and subjective bias.
* **Hidden Talent:** Government and Sports Authorities lack verified, structured data, causing significant raw talent to remain undiscovered and unutilized.

**Our Mission:** To provide every aspiring athlete, regardless of their location, with a free, scientific, and cheat-proof tool to prove their athletic potential.

## 🚀 The Solution: AI-Powered Talent Assessment

Pratibha Setu is a comprehensive platform that moves the assessment infrastructure from the stadium into the hands of the athlete via a mobile app.

| Component | Description | Benefit |
| :--- | :--- | :--- |
| **Mobile App** | Simple registration and video recording of predefined fitness tests (e.g., vertical jump, push-ups, shuttle run). | Universal access on Android/iOS devices. |
| **On-Device AI/ML** | Utilizes **TensorFlow Lite** for instant motion detection, repetition counting, and time measurement using the device camera. | Scientific, objective, and instant metric generation. |
| **AI Referee (Cheat Detection)** | Algorithms analyze video frames to reject tampered footage, false starts, or incorrect posture (e.g., half sit-ups). | Guarantees **transparency** and **fair assessment**. |
| **Secure Backend** | Verified, immutable performance data is uploaded securely and stored for officials. | Provides **data-driven decision-making** for authorities. |
| **Official Dashboard** | Web-based interface for coaches and sports authorities to analyze data, compare benchmarks, and visualize talent distribution. | Enables **targeted talent discovery** and resource allocation. |

## ✨ Unique / WOW Features

| Feature Name | Description | Impact |
| :--- | :--- | :--- |
| **Talent DNA Profile** | A unique "digital sports DNA card" for every athlete, summarizing key metrics like strength, endurance, speed, and flexibility. | Personalised training focus and holistic talent view. |
| **Geo-Sports Heatmap** | Officials can visualize talent density based on geographic location and sport-specific metrics (e.g., high wrestling aptitude in Haryana). | Strategic decision-making for national/state sports development. |
| **Gamified Challenges** | Features including leaderboards, badges (`Silver Jumper`), streak rewards, and level-ups. | Maintains high athlete motivation and long-term engagement. |
| **AR Overlay Training** | Provides basic real-time coaching via AR lines/arrows on the screen to help the athlete correct posture during a test. | Improves technique and test validity without a physical coach. |
| **Reward Integration** | Seamless notification system to instantly award top performers with verified scholarships, training camp invitations, or funding offers. | Direct and efficient talent channeling. |

## ⚙️ How It Works (End-to-End Flow)

1.  **Athlete Login:** Athlete registers, logs in, and selects a standardized test (e.g., 1-minute Sit-up Test).
2.  **Guided Recording:** The mobile camera opens with instructional overlays ("Stand back, start on the beep").
3.  **Real-time AI Analysis:** The **TensorFlow Lite** model tracks key joint points (pose detection) to accurately count reps, measure jump height, or track time.
4.  **Local Verification:** The AI Referee checks for cheating (e.g., half-reps, shaky video) and confirms the validity of the recording.
5.  **Secure Upload:** Verified video and AI-generated metrics are uploaded via end-to-end encryption to the AWS/GCP backend.
6.  **Instant Feedback:** The athlete immediately receives a detailed scorecard ("25 correct sit-ups, **Gold** level for 16-year-olds in Bihar") and a badge.
7.  **Official Review:** Coaches/Officials view the verified profile, metrics, and global ranking on the centralized **React/Angular Dashboard**.

## 🛠 Tech Stack

| Component | Technology | Reasoning |
| :--- | :--- | :--- |
| **Frontend (Mobile App)** | `Flutter` / `React Native` | Cross-platform development (Android & iOS) for maximum reach. |
| **On-Device AI/ML** | `TensorFlow Lite` / `MediaPipe` | Fast, low-latency, and accurate motion and pose detection directly on the smartphone. |
| **Backend API** | `Node.js` + `MongoDB` | Lightweight, scalable architecture suitable for handling millions of concurrent test uploads and data storage. |
| **Cloud/Hosting** | `AWS` / `Google Cloud` | Scalable object storage (S3/GCS) for video files and serverless functions for efficient processing. |
| **Dashboard (Web)** | `React.js` / `Angular` | Building a complex, data-heavy, and analytical interface for officials. |
| **Gamification & Auth** | `Firebase` + Custom APIs | Reliable user authentication, real-time leaderboards, and push notifications. |

## 🌍 Impact & Vision

Pratibha Setu is more than an app—it's an engine for **data-driven talent discovery**, poised to revolutionize Indian sports by achieving:

* **Democratization:** Giving equal opportunity to talent from the smallest villages.
* **Transparency:** Eliminating assessment bias through cheat-proof AI.
* **Efficiency:** Providing verified, structured data to central authorities for optimal allocation of scholarships and resources.
* **Scalability:** A single, centralized platform capable of testing millions of athletes without massive physical infrastructure investment.

---

### **Contribute**

This project is currently under active development. Please check the `CONTRIBUTING.md` file for details on how to get started.

### **License**

[Specify your license here, e.g., MIT License]
