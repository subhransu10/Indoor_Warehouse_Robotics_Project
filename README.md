# Please make sure that you are on the right branch before following the instructions.

https://github.com/user-attachments/assets/eccb5ec0-518e-43f4-a1fd-f3bfda473064

# Warehouse Robotics Project

**Platform:** Unity 2022.3.62f3  
**Robot:** Clearpath Husky A200  
**Project Duration:** 4–5 weeks  
**Environment:** Warehouse Simulation

## 1. Project Overview

The objective of this project is to develop and extend a warehouse robotics simulation involving a Clearpath Husky A200 mobile robot.

The Unity environment, a sample operator interface, and a basic robot URDF model (with attached sensors) are already provided. Students will implement specific functionalities related to robot control, environment interaction, sensor visualization, static/dynamic obstacle visualization, and operator interaction.

The goal is **to extend the existing simulation rather than build a new project from scratch**.
<p align="center">
  <img src="https://github.com/subhransu10/Indoor_Warehouse_Robotics_Project/blob/VRxRobotics2627/Main%20Poster.png" width="100%">
</p>


## 2. Getting Started

### 2.1 Project Setup

1. Download and install **Unity 2022.3.62f3** using [Unity Hub](https://unity.com/download).
2. Download the project from this [OneDrive link](https://unigeit-my.sharepoint.com/:u:/r/personal/s5302091_studenti_unige_it/Documents/Project%20Proposals%2026_27/Project_Warehouse.zip?d=w048a87aff3224994bef74bb58906dfa8&csf=1&web=1&e=M26jCo). Request access from the instructor if necessary.
3. Open the project in Unity Hub and load the `Environment_Warehouse` scene (if it is not already open).

### 2.2 Required Packages

Once the project is loaded, check whether the following packages are installed. Install any missing packages using **Window → Package Manager**.

**A. URDF Importer**

1. In Package Manager, click **+ → Add package from git URL**.
2. Paste the following URL:

   `https://github.com/Unity-Technologies/URDF-Importer.git?path=/com.unity.robotics.urdf-importer#v0.5.2`

3. Click **Add** and wait for installation.

**B. Unity glTFast**

1. In Package Manager, click **+ → Add package by name**.
2. Enter:

   `com.unity.cloud.gltfast`

3. Click **Add** to install.

**C. Universal Render Pipeline (URP)**

1. Open **Window → Package Manager → Packages: Unity Registry**.
2. Search for **Universal RP** and click **Install** (if not already installed).
3. In the Project window, check whether a URP Render Pipeline Asset already exists.
4. If none exists, right-click → **Create → Rendering → URP Asset (with Universal Renderer)**.
5. Go to **Edit → Project Settings → Graphics** and assign the URP Asset to **Scriptable Render Pipeline Settings**.
6. In **Edit → Project Settings → Quality**, ensure the active quality level uses the URP Asset (or inherits the Graphics default).

**Note:** Do not create a new URP Asset if the provided project already has one correctly assigned. If materials appear pink, check the material shaders and convert incompatible Built-in materials using **Window → Rendering → Render Pipeline Converter**.


### 2.3 Unity Project Structure

Familiarize yourself with the **Scene, Hierarchy, Inspector, and Project** windows.

Locate the following objects and components:

| Object / Component | Description |
|---|---|
| `Husky_a200` | Mobile robot model with attached sensors |
| `StudentModules_DROPIN` | Student module objects and interface components |
| `StudentUI_Canvas` | Sample operator interface |
| `HuskyDifferentialDrive` | Robot movement controller script |
| `Assets` | Imported vehicles, pedestrian characters, and other reusable assets |

**Note:** Some components may be located under child GameObjects or attached as scripts in the Inspector.

<p align="center">
  <img src="https://github.com/subhransu10/Indoor_Warehouse_Robotics_Project/blob/VRxRobotics2627/hierarchy.png" width="50%">
</p>

## 3. Student Tasks

Please take a look at the tasks and subtasks to get a clear picture of the project. You are responsible for implementing and testing them. Please note that although the tasks are a mandatory part of the project, if you feel that some aspects need modification, feel free to make changes (and mention them in your final project).

As you can see in the screenshot above, Student 1 can use 01_CameraModule (if he/she is working on the camera) and branch all the relevant actors/prefabs under it, and so on. This would allow for easier integration of the modules and would also help the tutors understand the modules and their functionalities.

In your case, since it is an individual project, you just have to work on one module and attach everything to it.


**Objective:** To implement a robot moving in an indoor warehouse environment. Try to recreate a scenario where the robot starts from a point and does the assigned task and reaches the goal.

**Tasks:**
- Implement forward, backward, and rotational movement using WASD and collision avoidance.
- Introduce additional obstacles and/or expand the existing environment.
- Visualize sensor data (LiDAR and camera is available with the husky) on the UI.
- Improve the interface to simplify teleoperation and reduce operator workload.

**Additional Notes:**
You can create your own scenario where you implement the functionalities of the sensors in an indoor setup scenario. Please note that the objects, actors and the other prefabs can be moved and edited as per the project requirements. Feel free to modify them. You also need to modify the interface and the visualization must only focus on the aspects that really is useful from a teleoperator's point of view.

<img width="1212" height="937" alt="Screenshot 2026-10-16 104601" src="https://github.com/user-attachments/assets/e5bcc646-647f-4352-92c8-e8d2eb36f2a8" />


## 4. General Requirements

- Use the provided Unity project and existing robot model.
- Keep all implementations modular and organized. **Name each module and its scripts clearly** to simplify evaluation.
- Avoid unnecessary modifications to unrelated components.
- Ensure that the implemented functionalities work correctly in Unity Play mode.

## 5. Evaluation and Grading

The module will be graded out of **100 points**.

| Criteria | Points |
|---|---:|
| Correct implementation of assigned tasks | 30 |
| Functionality and integration | 25 |
| Code organization and explanation | 20 |
| Final demonstration | 25 |
| **Total** | **100** |

## 6. Final Submission

Each student must submit:

1. **Unity Implementation:** Completed scripts, modified assets, and relevant project files.
2. **Demonstration Videos:** A short individual demonstration (2–3 minutes) and a combined working prototype video (no fixed time limit).
3. **Final Presentation and Report:** A concise explanation of the implementation, testing, results, and any limitations.

The final demonstration should show the assigned functionality working in the existing warehouse scene and, where applicable, integrated with the other modules.

**Important:** The evaluation will focus on correct functionality, integration with the provided project, and the student's understanding of their implementation. Unnecessary complexity is not expected.
