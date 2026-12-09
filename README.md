<img src="assets/banner.png" width="100%" alt="Haedong Yeo. Konkuk University GLOCAL, Biotechnology + Computer Engineering.">

# Haedong Yeo

**Biotechnology student (double major in Computer Engineering) at Konkuk University GLOCAL Campus, building edge Physical AI robots.**<br>
생명공학과 컴퓨터공학을 함께 공부하며, 엣지 Physical AI 로봇을 만듭니다.

<samp><a href="https://aa9800.github.io">Portfolio (aa9800.github.io)</a> · <a href="mailto:a980000a@gmail.com">a980000a@gmail.com</a></samp>

## Selected Work

<table>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/LabBot"><img src="assets/labkeeper-twin.jpg" width="300" alt="LabKeeper digital twin top view of the lab (sample inventory)"></a><br>
<sub>Digital twin view. Inventory shown is sample data served by a local mock, not the live lab.</sub>
</td>
<td valign="top">
<a href="https://github.com/aa9800/LabBot"><b>LabKeeper</b></a><br>
Raspberry Pi 5 robot for lab security and inventory. YOLO11n on NCNN runs at about 25.6 FPS (320 input) on the Pi, and an Isaac Sim digital twin maps the lab 1:1.<br><br>
<img src="assets/meter-labkeeper.png" width="300" alt="My share: about 81% of surviving lines"><br>
<b>Role (Team of 2):</b> Built the robot software, edge AI vision, digital twin, virtual lab, admin and safety features, and Supabase backend (about 81% of surviving lines by git blame); teammate built the first web frontend.<br>
<sub><samp>Raspberry Pi 5 · YOLO11n / NCNN · Isaac Sim · Supabase</samp></sub>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/mechadog"><img src="assets/mechadog-twin.jpg" width="300" alt="MechaDog control dashboard in 3D view with the built-in example factory scene"></a><br>
<sub>3D control dashboard showing the built-in example factory scene.</sub>
</td>
<td valign="top">
<a href="https://github.com/aa9800/mechadog"><b>MechaDog</b></a> · <a href="https://github.com/PJW-1/mechadog/releases/tag/demo-final">3-minute demo video</a><br>
Quadruped patrol robot with a factory-safety mode and a night-guard mode with badge authentication.<br><br>
<img src="assets/meter-mechadog.png" width="300" alt="My share: 127 of 501 pull requests"><br>
<b>Role (Team of 3, original repo <a href="https://github.com/PJW-1/mechadog">PJW-1/mechadog</a>):</b> Authored 127 of 501 PRs covering control dashboard integration, LiDAR integration, patrol logic, and the Korean voice assistant.<br>
<sub><samp>YOLOX-S / ONNX Runtime · Qwen2-VL-2B · LiDAR · FastAPI + WebSocket</samp></sub>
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
<img src="assets/meter-npu.png" width="300" alt="My share: the food Pi, one of three Pis"><br>
<b>Role (Team of 3):</b> Built the food Pi: data, training (mAP50 58.8%, Open Images single-object test, 13 classes, GPU FP32 before HEF compile), HEF compile, and the Pi app; teammates built the face Pi and the server Pi.<br>
<sub><samp>YOLOv8s · Hailo-8L (INT8 HEF) · ByteTrack · Raspberry Pi 5</samp></sub>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/Sillage"><img src="assets/sillage-hero.jpg" width="300" alt="Sillage landing page"></a>
</td>
<td valign="top">
<a href="https://github.com/aa9800/Sillage"><b>Sillage</b></a><br>
Fragrance-blending web app with RAG curation, MCP tools, and Blender-rendered bottles.<br><br>
<img src="assets/meter-solo.png" width="300" alt="My share: solo project"><br>
<b>Role:</b> Solo project.<br>
<sub><samp>React · FastAPI · RAG · MCP · Blender (Cycles)</samp></sub>
</td>
</tr>
<tr>
<td width="300" valign="top">
<a href="https://github.com/aa9800/Mirea"><img src="assets/study-archive.jpg" width="300" alt="Study Archive list page with coursework entries"></a>
</td>
<td valign="top">
<a href="https://github.com/aa9800/Mirea"><b>Study Archive</b></a><br>
Coursework archive that auto-commits each entry to GitHub.<br><br>
<img src="assets/meter-solo.png" width="300" alt="My share: solo project"><br>
<b>Role:</b> Solo project.<br>
<sub><samp>React · TypeScript · Vite · Node.js + Express</samp></sub>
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
<b>Role (Graduation team project):</b> Led planning and the content and UX design as team lead. In 2026 I took it over solo for a public release (security fixes and tests, Docker setup, Korean/English UI, a full redesign, daily API caps). For that rework, AI coding tools (Claude Code, agy) wrote the code; I set the direction and reviewed every change.<br>
<sub><samp>React · TypeScript · Vite · Node.js + Express · MySQL · Redis · Google / Kakao Maps</samp></sub>
</td>
</tr>
</table>

## Focus & Stack

| Area | Stack |
| :--- | :--- |
| **Physical AI & Edge** | Raspberry Pi 5 · Hailo-8L NPU · YOLO11n / NCNN · YOLOv8s / HEF · YOLOX-S / ONNX Runtime · LiDAR |
| **Simulation & 3D** | Isaac Sim · Blender (Cycles) |
| **LLM Tools & VLM** | Qwen2-VL-2B · RAG · MCP |
| **Web & Backend** | React · TypeScript · Vite · FastAPI · WebSocket · Node.js · Express · MySQL · Redis · Supabase · Google / Kakao Maps |
