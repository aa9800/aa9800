<img src="assets/banner.png" width="100%" alt="Haedong Yeo. Robot simulation in Isaac Sim, vision on real robots. Top view of the simulated lab with the recorded patrol path.">

# Haedong Yeo

**I build robot simulations in Isaac Sim and vision systems for real robots, and I measure both.**<br>
B.S. in Biotechnology with a double major in Computer Engineering, Konkuk University GLOCAL Campus (2026).<br>
Isaac Sim으로 로봇 시뮬레이션을 만들고, 실제 로봇과 엣지 기기에 비전 시스템을 올립니다. 시뮬레이션도 실물도 측정해서 확인합니다.

<samp><a href="https://aa9800.github.io">Portfolio (aa9800.github.io)</a> · <a href="mailto:a980000a@gmail.com">a980000a@gmail.com</a></samp>

## Selected Work

<table>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/LabBot"><img src="assets/labkeeper-sim.jpg" width="300" alt="Isaac Sim render of the LabKeeper robot on the floor of the virtual lab"></a><br>
<sub>The simulated robot in the Isaac Sim lab.</sub>
</td>
<td valign="top">
<a href="https://github.com/aa9800/LabBot"><b>LabKeeper</b></a><br>
A robot for biotech labs, built twice: once on a Raspberry Pi 5 and once in Isaac Sim. One web console can control either of them. One simulated patrol lap ended <a href="https://github.com/aa9800/LabBot/blob/main/docs/measurements/2026-12-22-isaac-patrol.md">0.16 m from its start</a>.<br><br>
<b>Role (Team of 2):</b> The Isaac Sim lab and simulated robot, the software and vision on the real robot, and the backend. My teammate built the first web frontend. AI coding tools (Claude) helped write the code.<br>
<sub><samp>Isaac Sim · OpenUSD · Raspberry Pi 5 · YOLO11n / NCNN</samp></sub>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/mechadog"><img src="assets/mechadog-twin.jpg" width="300" alt="MechaDog control dashboard in 3D view with the built-in example factory scene"></a><br>
<sub>3D control dashboard showing the built-in example factory scene.</sub>
</td>
<td valign="top">
<a href="https://github.com/aa9800/mechadog"><b>MechaDog</b></a> · <a href="https://github.com/PJW-1/mechadog/releases/tag/demo-final">3-minute demo video</a><br>
A four-legged patrol robot that works either as a night guard or as a factory safety checker. A person confirms alarms on the control screen and can stop the robot at any time. Our team won the Excellence Award (우수상) at the final showcase of a youth Physical AI work-experience program in December 2026.<br><br>
<b>Role (Team of 3, original repo <a href="https://github.com/PJW-1/mechadog">PJW-1/mechadog</a>):</b> Finding the robot's position on a LiDAR map and following the patrol route, the C++ firmware that sends LiDAR scans over Wi-Fi, and a tool that turns the map into walls in Isaac Sim. A teammate wrote the first version of mapping and localization. I also worked on the dashboard and the Korean voice assistant. AI coding tools helped write the code; I was responsible for the LiDAR design, integration and tests on the real robot.<br>
<sub><samp>LD19 LiDAR · ROS 2 · ESP32 (C++) · Isaac Sim (USD) · FastAPI</samp></sub>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/npu-on-device"><img src="assets/npu-v5-ap50.jpg" width="300" alt="Per-class AP50 of the V5 YOLOv8s model on the Open Images single-object test, 13 classes"></a><br>
<sub>V5 per-class AP50 on real single-object photos (Open Images test, 13 classes, GPU FP32), before HEF compile.</sub>
</td>
<td valign="top">
<a href="https://github.com/aa9800/npu-on-device"><b>NPU On-Device</b></a><br>
Refrigerator produce recognition on a Raspberry Pi 5 with a Hailo-8L NPU: 15-class YOLOv8s compiled to an INT8 HEF, with tracking and in/out counting. On the Pi, detection takes 18.7 ms per frame on the NPU versus 391 ms on the CPU. Not yet evaluated in a real refrigerator.<br><br>
<b>Role (Team of 3):</b> Built the food Pi: data, training (mAP50 58.8%, Open Images single-object test, 13 classes, GPU FP32 before HEF compile), HEF compile, and the Pi app; teammates built the face Pi and the server Pi.<br>
<sub><samp>YOLOv8s · Hailo-8L (INT8 HEF) · ByteTrack · Raspberry Pi 5</samp></sub>
</td>
</tr>
</table>

## Also Built

<table>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/Sillage"><img src="assets/sillage-hero.jpg" width="300" alt="Sillage landing page"></a>
</td>
<td valign="top">
<a href="https://github.com/aa9800/Sillage"><b>Sillage</b></a><br>
Fragrance-blending web app with RAG curation, MCP tools, and Blender-rendered bottles.<br><br>
<b>Role:</b> Solo project.<br>
<sub><samp>React · FastAPI · RAG · MCP · Blender (Cycles)</samp></sub>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/travel-planner"><img src="assets/tripflow-home.jpg" width="300" alt="TripFlow home page: hero banner, the four-step flow from video to shared route, and the language toggle"></a><br>
<sub>Home page captured in a local development environment (English UI).</sub>
</td>
<td valign="top">
<a href="https://github.com/aa9800/travel-planner"><b>TripFlow</b></a><br>
Travel planner that extracts place candidates from YouTube travel video captions (yt-dlp, rule-based + optional Gemini), verifies them via Kakao Maps in Korea and Google Maps abroad, and displays per-day routes with leg travel times and distances once you arrange places by day. It does not auto-generate a full itinerary from a video alone.<br><br>
<b>Role (Graduation project):</b> Planned and built it myself, with a little help from a friend, using AI coding tools (Claude Code and agy) along the way.<br>
<sub><samp>React · TypeScript · Vite · Node.js + Express · MySQL · Redis · Google / Kakao Maps</samp></sub>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/Mirea"><img src="assets/study-archive.jpg" width="300" alt="Study Archive list page with coursework entries"></a>
</td>
<td valign="top">
<a href="https://github.com/aa9800/Mirea"><b>Study Archive</b></a><br>
Coursework archive that auto-commits each entry to GitHub.<br><br>
<b>Role:</b> Solo project.<br>
<sub><samp>React · TypeScript · Vite · Node.js + Express</samp></sub>
</td>
</tr>
</table>

## Focus & Stack

| Area | Stack |
| :--- | :--- |
| **Physical AI & Edge** | Raspberry Pi 5 · Hailo-8L NPU · YOLO11n / NCNN · YOLOv8s / HEF · YOLOX-S / ONNX Runtime · LD19 LiDAR · ROS 2 · ESP32 (C++) |
| **Simulation & 3D** | Isaac Sim · OpenUSD · Blender (Cycles) |
| **LLM Tools & VLM** | Qwen2-VL-2B · RAG · MCP |
| **Web & Backend** | React · TypeScript · Vite · FastAPI · WebSocket · Node.js · Express · MySQL · Redis · Supabase · Google / Kakao Maps |
