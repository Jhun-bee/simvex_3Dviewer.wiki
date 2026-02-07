# SimVex 3D Viewer: User Experience Scenarios

These scenarios are designed for **Demo Day** to showcase the full capabilities of the SimVex 3D Viewer, particularly its context-aware **AI Teacher** and adaptive learning lifecycle.

---

## 👤 User Profile 1: The Exam-Prep Student
**Name:** Min-soo (21, Mechanical Engineering Major)  
**Goal:** Master the "V4 Engine" internal combustion logic for an upcoming midterm.  
**Tech Level:** High (Gen-Z, comfortable with 3D tools and AI).

### 🎬 Scenario: Mastery through Visualization
1.  **3D Learning:** Min-soo opens the **V4 Engine** model. He uses the **Explode Slider** to see how the **Piston** and **Connecting Rod** fit into the **Crankshaft**.
2.  **AI Q&A (Topic Extraction):**
    *   *User:* "피스톤이 정지 상태에서 어떻게 움직이기 시작해?" (How does the piston start moving from rest?)
    *   *AI Teacher:* "좋은 질문입니다! 바로 **4행정 사이클**의 '폭발(Power)' 단계 때문입니다. 점화 플러그가 연소실의 혼합기를 폭발시키면 그 팽창력이 피스톤을 아래로 밀어내며..."
    *   *System Note:* The AI backend identifies **"피스톤"**, **"4행정"**, **"폭발"** as topics learned.
3.  **Note-Taking:** Min-soo clicks the **Bookmark** icon on the AI's explanation. It's automatically saved to his **Note Panel** with a tag to the `Piston` part.
4.  **Adaptive Quiz:** Min-soo starts a quiz.
    *   *Quiz Logic:* Because he just learned about pistons and 4-stroke cycles, the **Quizzer Agent** prioritizes Question `q1` ("피스톤의 직선 운동을 회전 운동으로 변환하는 부품은?") and generates a new adaptive question about the power stroke.
5.  **Exporting:** After scoring 100%, Min-soo exports a **PDF Study Summary**. The PDF includes his custom notes, the AI conversation highlights, and his quiz results (topics mastered: 피스톤, 4행정).

---

## 👤 User Profile 2: The Junior Field Technician
**Name:** Ji-won (28, Junior Maintenance Engineer)  
**Goal:** Learn the disassembly sequence of a **Drone** for field repairs without damaging the carbon fiber frame.  
**Tech Level:** Moderate (Prefers hands-on, practical instructions).

### 🎬 Scenario: Precision Troubleshooting
1.  **3D Learning:** Ji-won selects the **Drone** model. He uses the **Part Interaction** feature to click on the **Impeller Blade**. He sees the `material: 'Plastic'` and `role: '추진력 생성'` data in the **Part Info** panel.
2.  **AI Q&A (Quick Action):** Ji-won is unsure about the gear assembly. He clicks the **Quick Action: "이 부품 설명"** while the **Arm gear** is selected.
    *   *AI Teacher:* (Streaming real-time) "**Arm gear**는 모터의 회전력을 프로펠러로 전달하는 핵심 부품입니다. 재질은 내마모성이 강한 강화 플라스틱이며..."
3.  **Source Citations:** Ji-won notices the **"참고 자료 (1)"** link at the bottom of the AI response. Expanding it shows: `[Drone_Maintenance_Manual_v2.pdf] - Section: Gear Assembly (95% relevance)`.
4.  **Note-Taking:** He adds a manual note: *"Arm gear 교체 시 기어 이빨(teeth)의 마모도를 먼저 체크할 것."*
5.  **Exporting:** He exports the summary to his tablet. This becomes his "Pocket Guide" while he works on the actual drone at the site.

---

## 👤 User Profile 3: The Educational Content Creator
**Name:** Dr. Sarah (45, Engineering Professor)  
**Goal:** Use the tool to create a "Easy Level" tutorial for non-majors using the **Robot Arm**.  
**Tech Level:** High (Experienced in curriculum design).

### 🎬 Scenario: Lowering the Learning Barrier
1.  **3D Learning:** Dr. Sarah navigates the **Robot Arm**'s 6-axis joints. She uses the **Transparency mode** (Debug feature) to show the internal gears.
2.  **AI Q&A (Simplified Mode):** She uses the **Quick Action: "쉽게 설명"**.
    *   *User:* "6축 로봇 팔의 자유도(DOF)를 초등학생도 이해할 수 있게 설명해줘."
    *   *AI Teacher:* "로봇 팔의 **자유도**는 우리 사람의 팔과 비슷해요! 어깨에서 3번, 팔꿈치에서 1번, 손목에서 2번 움직일 수 있는 것처럼, 6번의 방향으로 움직일 수 있다는 뜻이죠. 그래서 아주 복잡한 동작도 척척 해낼 수 있답니다!"
3.  **Adaptive Quiz (High Difficulty):** To test her own knowledge before the lecture, she sets the quiz to maximum difficulty.
    *   *Quizzer Agent:* Sees she has 100% accuracy in previous sessions and generates a complex multi-choice question about **Inverse Kinematics** and the **End Effector** movement.
4.  **Exporting:** She exports the "Study Summary". She will use the AI's simplified explanations and the 3D-captured thumbnails in her lecture slides for the next day.

---

## 💡 Demo Day Highlights for Judges
- **RAG Integration:** Mention how the AI Teacher cites actual maintenance PDFs (Scenario 2).
- **Context Preservation:** Highlight how selecting a 3D part automatically changes the AI's "brain" context (Scenario 1 & 2).
- **Progressive Disclosure:** Show how the Quizzer Agent "remembers" what the student asked and tests them on it (Scenario 1).
- **Professional Export:** Showcase the PDF as a bridge between the digital twin and real-world application.
