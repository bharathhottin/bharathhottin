<h1 align="center">Hi, I'm Bharath Javahar Hottin 👋</h1>

<p align="center">
  <b>Entry-level Physical Design & ML Engineer</b><br>
  RTL-to-GDSII · ICC2 · PrimeTime · STA · TCL &nbsp;|&nbsp; Python · scikit-learn · FastAPI · AWS
</p>

<p align="center">
  📍 Bengaluru, India &nbsp;·&nbsp; 🟢 Open to work &nbsp;·&nbsp; ⚡ Immediate joiner &nbsp;·&nbsp; ✈️ Open to relocation
</p>

<p align="center">
  <a href="https://linkedin.com/in/bharath-j-hottin"><img src="https://img.shields.io/badge/LinkedIn-bharath--j--hottin-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:bharathhottin2003@gmail.com"><img src="https://img.shields.io/badge/Email-bharathhottin2003%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.instagram.com/bharath_hottin_18/"><img src="https://img.shields.io/badge/Instagram-bharath__hottin__18-E4405F?logo=instagram&logoColor=white" alt="Instagram"></a>
</p>

---

## 🚀 About me

I take designs all the way through: an SoC block from floorplan to sign-off in **Synopsys ICC2**, and a machine learning model from messy raw data to a **live app on AWS**.

- 🔲 **Physical design:** full block-level flow on ORCA_TOP (32 nm, 40 macros, 52K+ cells, 450 MHz), with timing closed in PrimeTime through ECO iterations and the flow automated in TCL.
- 🤖 **Machine learning:** end-to-end projects with honest evaluation, FastAPI backends, Streamlit front ends and EC2 deployment.
- 🔌 **FPGA & embedded:** Verilog designs on a Tang Nano 9K (up to a full-duplex UART), plus an Arduino-based IoT parking system.
- 🎯 **Looking for:** full-time roles in **Physical Design, STA, ASIC backend** or **AI/ML engineering**.
- 💡 **Interested in:** where AI meets chip design, from ML-assisted timing and congestion prediction to automating repetitive PD work.

> Checking whether the numbers are real before trusting them is the same habit I bring to timing reports.

---

## 💼 Experience & training

**Advanced Diploma in ASIC Design – Physical Design** · *VLSI GURU Institute of VLSI Design, Bengaluru* · Apr 2025 – Jan 2026
- Implemented the ORCA_TOP SoC block netlist-to-GDSII in Synopsys ICC2: floorplanning, power planning, placement, CTS, routing and sign-off.
- Ran STA in PrimeTime and fixed setup and hold violations through ECO iterations until timing closed.
- Wrote TCL scripts to automate constraint loading, stage checks and report generation.

**VLSI Design Engineer Intern** · *Rooman Technologies Pvt. Ltd, Bengaluru* · Sep 2024 – Feb 2025
- Took an 8-bit magnitude comparator from Verilog RTL to a DRC-clean GDSII using OpenLane, Yosys and OpenROAD.

---

## 🔥 Featured projects

### 🔲 VLSI / Physical design

| Project | What it is | Stack |
|---|---|---|
| [**ORCA_TOP Multi-Voltage Block**](https://github.com/bharathhottin/ORCA_TOP-Multi-Voltage-Block) | Block-level PD of a multi-voltage SoC block: **40 macros, 52,047 standard cells, 450 MHz**. Floorplan → power plan → placement → CTS → routing → DRC/LVS/DFM, timing closure via ECO. Repo includes the TCL scripts for every stage, StarRC SPEF extraction decks and the PrimeTime script. | ICC2 · PrimeTime · StarRC · DC · TCL · SAED32 |
| **8-bit Magnitude Comparator – RTL to GDSII** | Complete open-source flow: RTL verified on EDA Playground, synthesized with Yosys, routing congestion, timing and DRC issues debugged to a sign-off-ready GDSII. | OpenLane · OpenROAD · Yosys · Verilog |
| [**FPGA Projects – Tang Nano 9K**](https://github.com/bharathhottin/FPGA_Projects) | 8 Verilog designs that build up from a single AND gate to counters, an LFSR random-number transmitter and a **full-duplex UART Q&A** design with a multi-state FSM. Flow diagrams for each. | Verilog · Gowin GW1NR-9 · UART · FSM |

### 🤖 Machine learning

| Project | What it is | Results |
|---|---|---|
| [**Dr.ML – Multi-Disease Predictor**](https://github.com/bharathhottin/Dr.ML-Multi-Disease-Predictor) | Predicts diabetes and heart-disease risk from clinical values. Two tuned pipelines, one FastAPI route, a multi-page Streamlit app, deployed on AWS EC2. Zero-as-missing values median-imputed; duplicate rows kept in the same fold with `GroupShuffleSplit` / `StratifiedGroupKFold`. | Diabetes (SVC): **0.83 ROC AUC**, 0.78 recall · Heart (RF): **81.4% acc**, 0.90 recall, 0.89 ROC AUC |
| [**MedBuddy.ML**](https://github.com/bharathhottin/Med-Buddy-ML) | Heart-disease risk from 13 clinical values. Found that **723 of 1,025 rows were exact duplicates**, so used grouped splits to avoid an inflated score. FastAPI + Streamlit on EC2. | **81.4% accuracy, 0.90 recall**: catches ~9 of 10 cases |
| [**Netflix Content Type Predictor**](https://github.com/bharathhottin/Netflix_Content_Type_Predictor_System) | Movie or TV Show from director, dates, rating and genres. Leaky `duration` column dropped; 7 classifiers compared with CV; SVC tuned with grid search. FastAPI + Streamlit. | **97.6% accuracy, 0.96 F1** on a held-out set |

### 🔧 Embedded & academic

- **IoT Registered Smart Parking System** *(team lead)*: RFID vehicle authentication, IR-sensor bay detection, servo-driven gate and a 16×2 I2C LCD on an Arduino UNO, written in Embedded C.
- **Image Processing System in MATLAB** *(final-year project)*: GUI for grayscale/binary conversion, complement, histogram analysis, edge detection and rotation on live and stored images.

---

## 🛠 Tech stack

**Physical design & STA**
<br>
![ICC2](https://img.shields.io/badge/Synopsys-ICC2-5A2D82)
![PrimeTime](https://img.shields.io/badge/Synopsys-PrimeTime-5A2D82)
![Fusion Compiler](https://img.shields.io/badge/Synopsys-Fusion%20Compiler-5A2D82)
![Design Compiler](https://img.shields.io/badge/Synopsys-Design%20Compiler-5A2D82)
![StarRC](https://img.shields.io/badge/Synopsys-StarRC-5A2D82)
![IC Validator](https://img.shields.io/badge/Synopsys-IC%20Validator-5A2D82)
![OpenLane](https://img.shields.io/badge/OpenLane-OpenROAD-2E7D32)
![Yosys](https://img.shields.io/badge/Yosys-synthesis-2E7D32)

Floorplanning · power planning · macro placement · CTS · routing · ECO · congestion analysis · setup/hold fixing · OCV/AOCV · MCMM · crosstalk & SI · DRC/LVS/antenna · PPA optimization

**HDL & scripting**
<br>
![Verilog](https://img.shields.io/badge/Verilog-HDL-informational)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-HDL-informational)
![TCL](https://img.shields.io/badge/TCL-scripting-informational)
![Shell](https://img.shields.io/badge/Shell-scripting-4EAA25?logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![C](https://img.shields.io/badge/C%20%2F%20Embedded%20C-A8B9CC?logo=c&logoColor=black)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8)

**ML, backend & cloud**
<br>
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonwebservices&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

---

## 🎓 Education

| Qualification | Institution | Year | Score |
|---|---|---|---|
| **B.E., Electronics & Communication Engineering** | SKSVMA College of Engineering & Technology (VTU), Lakshmeshwar, Gadag | 2021 – 2025 | CGPA 7.6 |
| **PUC** | Vijaya PU College, Bengaluru | 2019 – 2021 | 63% |
| **Class 10 (CBSE)** | Sri Sri Ravishankar Vidya Mandir, Bengaluru | 2018 – 2019 | 62% |

---

## 🏅 Certifications

| Certification | Issuer | Date |
|---|---|---|
| Advanced Diploma in ASIC Design – Physical Design (Synopsys IC Compiler) | VLSI GURU Institute of VLSI Design | Apr 2025 – Jan 2026 |
| VLSI Design Engineer Training | Rooman Technologies | Sep 2024 – Feb 2025 |
| VLSI SoC Design using Verilog HDL | Maven Silicon | Oct – Nov 2024 |
| Cadence EDA Tools for Schematic Capture & Simulation | ekLakshya Innovation Labs | Feb 2024 |
| Machine Learning | Udemy | Nov 2026 |
| Google AI Professional Certificate | Google / Coursera | Jun 2026 |
| Google AI Essentials | Google / Coursera | Jun 2026 |
| Foundations of Prompt Engineering | AWS Training & Certification | Apr 2026 |
| Python using AI | AI for Techies | Jan 2026 |

---

<p align="center">
  💬 Open to <b>Physical Design, STA, ASIC backend and AI/ML</b> roles. The fastest way to reach me is
  <a href="https://linkedin.com/in/bharath-j-hottin">LinkedIn</a> or
  <a href="mailto:bharathhottin2003@gmail.com">email</a>.
</p>
