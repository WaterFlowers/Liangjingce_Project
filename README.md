# Liangjing Ce: Historical-Geographic Spatial Data Science and Real-Time Decision System with C++ Parallel Optimization and RAG Enhancement

[![C++17](https://img.shields.io/badge/C++-17-blue.svg)]()
[![Python](https://img.shields.io/badge/Python-3.10+-yellow.svg)]()
[![UE5](https://img.shields.io/badge/UE5-5.4-black.svg)]()
[![HPC](https://img.shields.io/badge/HPC-ThreadPool-red.svg)]()

## Project Notes 
•	Code Scope:  
GitHub hosts only the core code modules. The complete project files (including the UE5 project and data assets) are available through my personal website.    
•	Runtime Environment:   
Running the full system requires Unreal Engine 5.4 (C++) plus its required environment dependencies and the Cesium for Unreal plugin.    
### Version Compatibility:  
•	Unreal Engine 5.4 (C++)  
•	Visual Studio 2022 17.4 or later; 17.8 recommended (default)  
### Adding Required Workloads 
In the installer's Workloads tab, under Desktop & Mobile, enable the following options:  
•	.NET desktop development  
•	Desktop development with C++  
•	.NET Multi-platform App UI development  
Under Gaming, enable Game development with C++.  
### Adding Required Components
In the installer's Installation Details panel, expand Game development with C++ and enable the following options:  
•	C++ profiling tools  
•	C++ AddressSanitizer  
•	Windows 10 or 11 SDK (10.0.18362 or newer)  
•	Unreal Engine installer  
For detailed instructions on setting up the Unreal Engine C++ environment, see the official Unreal Engine documentation:   
https://dev.epicgames.com/documentation/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine  
For detailed Cesium for Unreal:   
https://cesium.com/platform/cesium-for-unreal/  
•	Implementation Notes: Some UI and interaction logic is implemented with UE5 Blueprints, and project paths must be configured for your local environment.  
•	Development Status: The system is still under active development. Some modules may be unstable; feedback and suggestions are welcome.  
•	Full Documentation: For a complete project introduction, technical design, and development log, visit my personal website.  
### personal website and download link  
My personal website: https://waterflowers.github.io/   
Project download link: ------------ (~20 GB)  

## Abstract

This project builds a high-performance spatial computing and data science system for historical geography research. Its core decision-making scenario is the optimization of canal transport and granary storage for the twin capitals of the Tang Dynasty — Chang'an, the primary capital, and Luoyang, the eastern capital.   
By integrating multi-source spatial data with historical records, the system forms a complete closed-loop technical pipeline spanning data acquisition, spatial analysis and modeling, knowledge-augmented retrieval, and immersive visualization. Architecturally, the project strictly follows the principle of separating offline heavy computation from online real-time services:  
a Python offline pipeline handles computation-intensive spatial analysis and knowledge base construction, while a C++ online server handles high-concurrency, low-latency real-time conversation and RAG retrieval.   
To address the server's performance bottleneck under concurrent load, the project implemented a fixed-size thread pool based on std::thread, std::mutex, and std::condition_variable, replacing the original std::async dynamic thread creation approach, and verified the improvement through perf flame graph analysis.   
The system is not only a technical exploration in historical geography research, but also a comprehensive showcase across high-performance computing, data science, and systems engineering.  
The core objective of "Liangjingce" (Two Capitals Strategy) is to solve the following problem:  
Under the terrain, water-system, and security constraints of the Tang Dynasty, how should granary site selection and transport routes between Chang'an and Luoyang be optimized?   
This project implements a complete technical pipeline from raw geographic data → modeling and analysis → high-performance computing → immersive 3D visualization.   
The system integrates the following modules:  
•	Data Science (spatial modeling and analysis)  
•	High-Performance Computing (C++ concurrency optimization)  
•	Retrieval-Augmented Generation (RAG)  
•	Real-time Speech (UE5 C++ – Tencent ASR/TTS – DeepSeek API)  
•	3D Immersive Visualization (UE5 + Cesium)  

## 1. Project Background and Problem Definition
The Tang Dynasty was the peak of China's ancient dynasties, and canal transport (漕运) was a vast undertaking that sustained the empire's lifeline. The capital, Chang'an, covered 84 square kilometers with a population exceeding one million, creating an enormous demand for grain.
The Guanzhong region, however, produced limited grain, so supplies had to be shipped over long distances from the Jianghuai region to Guanzhong via the Yellow River and the Wei River.Luoyang, situated at a water–land transfer hub, was a key node in the canal transport system. 
Yet difficult terrain, shifting river courses, and granary layout long troubled the Tang Dynasty's decision-makers.   
<img width="865" height="774" alt="image" src="https://github.com/user-attachments/assets/31e66445-ca09-4e71-a271-0ec8b17e6932" />

This project addresses a core decision problem: how to optimize the canal transport and granary storage nodes between Chang'an and Luoyang while minimizing the combined cost of transportation and construction. The data-science significance of this problem lies in integrating multi-source spatiotemporal data (terrain elevation, water system distribution, and historical records), building a spatial multi-criteria decision model, and presenting the results through AI-enhanced interactive explanation.
It spans the four core competencies required of data science: data management, statistics, data visualization, and cross-disciplinary problem solving. The project is also a typical high-performance computing scenario.    
When users interact with the digital human through real-time voice conversations, the system must complete a series of computation-intensive tasks — speech recognition, knowledge base retrieval, large model scheduling, and speech synthesis — within millisecond-level latency. This places stringent demands on the server's concurrent processing capacity, resource scheduling efficiency, and response latency, providing a real-world scenario for C++ parallel optimization.
In addition, analysis of the historical geographic spatial data shows that the top-3 ancient canal transport and granary storage sites are concentrated around Luoyang. This corroborates the historical fact that Luoyang served as a transshipment station supplying the capital, and fully demonstrates the system's scientific validity and practical value.    
## 2. Technology Stack

| Category |-  |-  |-  |-  |-  |-  |-  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|High-Performance Server | C++17 | cpp-httplib | nlohmann/json | SQLite3 | fixed-size thread pool |  |  |
| Data Science | Python 3.9 | NumPy | Pandas | GeoPandas | Rasterio | SciPy | scikit-image |
| AI Enhancement | SQLite | FTS5 | DeepSeek API |  |  |  |  |
| Visualization | Unreal Engine 5.4 (UE C++) | Cesium for Unreal | MetaHuman | Blender |  |  |  |
|Real-time Speech| Tencent ASR/TTS |  |  |  |  |  |  |
|Build & Deployment | CMake | Docker (later stage) | Linux (Ubuntu 22.04) |  |  |  |  |

---

## 3. Project Demonstration & Key Results 
### 3.1 System Demonstration  
 #### 3.1.1 Complete System Demo Video  
### 3.2 Spatial Analysis & System Visualization  
#### 3.2.1 Historical Geographic Context  

<img width="865" height="646" alt="image" src="https://github.com/user-attachments/assets/a2caf643-cd8f-4da1-b8f5-91543dcde38a" />

#### 3.2.2 Terrain Analysis

#### 3.2.3 Spatial Cost Analysis

#### 3.2.4 Warehouse Suitability Analysis

#### 3.2.5 UE5 Interactive Visualization

### 3.3 Core Performance & Evaluation Results

#### 3.3.1 Thread Pool Performance Comparison

#### 3.3.2 Service Response Latency

#### 3.3.3 RAG Retrieval Evaluation

#### 3.3.4 Historical Spatial Validation

#### 3.3.5 CPU Performance Profiling

#### 3.3.6 System Integration Results

## 4. Core Features

### 4.1 Immersive Reconstruction of Historical Scenes
Build a 1:1 recreation of the city of Chang'an in UE5, combined with a MetaHuman digital human to provide an interactive experience.

### 4.2 AI Character Dialogue System
Real-time voice conversation via ASR + LLM + TTS, simulating the decision-making process of a "Tang Dynasty official."

### 4.3 Spatial Decision Analysis Mode
Switch to the Cesium globe view for macroscopic analysis of terrain, water systems, and routes.

### 4.4 Multi-Factor Spatial Modeling (WLC)
Based on the weighted linear combination model:

- Slope
- Water Distance
- Distance to City
- Flood Risk

### 4.5 Optimal Route Computation and Visualization
Python computes the optimal transport route, which is then visualized in UE5 using geographic coordinates.

### 4.6 RAG-Based Knowledge System
Incorporates historical texts — such as the Old Book of Tang（《旧唐书》）, the New Book of Tang（《新唐书》）, and the Tang Huiyao（《唐会要》） — for retrieval augmentation, ensuring that AI responses are grounded in factual evidence.

