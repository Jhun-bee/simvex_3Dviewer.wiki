# Welcome to the SimVex 3D Viewer Wiki! 🚀

**SimVex 3D Viewer** is a professional 3D mechanical simulation and education platform designed to revolutionize how we learn about machine assembly, disassembly, and engineering logic.

---

## 🔧 Core Capabilities

### 1. Interactive 3D Visualization
Experience high-fidelity 3D models of complex machinery with real-time controls.
- **Exploded Views**: Visualize the internal structure using the **Explode Slider**.
- **Part Interaction**: Click on any component to see its metadata, material, and role.
- **Dynamic Camera**: Smooth orbit, zoom, and pan controls to inspect every angle.

### 2. Context-Aware AI Teacher 🧠
Our AI Teacher is integrated directly into the 3D scene, providing intelligent assistance based on what you are viewing.
- **RAG (Retrieval-Augmented Generation)**: Answers questions using actual maintenance manuals and technical documents.
- **Adaptive Explanations**: Ask for "Simplified" mode for beginners or "Advanced" for experts.
- **Source Citations**: Every technical answer includes links to the source documentation for verification.

### 3. All-in-One Learning Lifecycle
Track your progress from curiosity to mastery.
- **Note-Taking & Bookmarks**: Save AI explanations and custom notes directly to specific 3D parts.
- **Adaptive Quizzes**: Test your knowledge with questions that adapt based on your interaction history.
- **PDF Study Summary**: Export your notes, AI insights, and quiz results into a professional report for offline study or field use.

---

## 📖 How to Use SimVex

### Step 1: Explore the 3D Scene
Select a model (e.g., **V4 Engine**, **Drone**, or **Suspension**) from the menu. Use your mouse or touch controls to navigate. Use the **Explode** button/slider to see how parts fit together.

### Step 2: Consult the AI Teacher
Unsure how a part works? Click the part and use the **"Ask AI"** button. You can ask anything from "How do I disassemble this?" to "What is the physics behind this stroke cycle?".

### Step 3: Record Your Insights
Capture important information as you learn. Use the **Bookmark** icon on AI responses or add manual notes in the **Learning Panel**. These are tagged to the current model state.

### Step 4: Validate and Export
Once you feel confident, take a **Quiz**. The system will prioritize testing you on the topics you've explored. Finally, click **Export PDF** to take your learning with you.

---

## 🛠 Supported Machinery
We are constantly expanding our library. Current status:

| Machine | Parts | Assembly/Disassembly | Status |
| :--- | :---: | :---: | :--- |
| **Suspension** | 5 | ✅ Complete | Production Ready |
| **Drone** | 8 | 🚧 In Progress | Beta Testing |
| **Robot Arm** | 5 | 🚧 In Progress | Development |
| **V4 Engine** | 9 | ⏳ Planned | R&D |

---

## 💻 Developer Information
SimVex is built with a modern **Hook Pattern Architecture** for high modularity and performance.
- **Frontend**: React + TypeScript + Vite
- **3D Engine**: Three.js + React Three Fiber
- **State**: Zustand
- **Backend**: Python (FastAPI) + RAG Pipeline

For deeper architectural details, check out our [Technical Guide](HOOK_GUIDE.md).

---

> [!TIP]
> **Pro Tip**: Use the `Transparency Mode` (Debug feature) to see internal gear movements in real-time without exploding the model!

---
*Created for the Blaybus 2026 Hackathon.*  
**Version**: v0.3.1
