🤖 Project: Jarvis Cyberdeck

A Physical AI Command Center powered by OpenClaw & Raspberry Pi 5

🌌 The Vision

The Jarvis is a dedicated hardware node designed to bridge the gap between digital AI agents and physical workspace utility. Built using the OpenClaw framework, this "Cyberdeck" serves as an autonomous assistant capable of executing code, monitoring infrastructure, and providing real-time data visualization via a multi-screen 3D-printed enclosure.

Instead of a hidden background process, the AI is given a physical presence—complete with system "vitals," a primary interaction terminal, and an expressive digital avatar that reacts to the agent's internal state.

🛠 Features

Agentic Framework: Powered by OpenClaw for tool-use, file management, and autonomous task execution.

Triple-Screen Interface:

Primary LCD (5" DSI): Main terminal for logs, code execution, and dashboarding.

Vitals OLED (0.96" I2C): Dedicated real-time monitoring of CPU load, Temperature, and Network latency.

Persona OLED (0.96" I2C): A reactive "AI Face" that changes animations based on OpenClaw status (Thinking, Idling, Warning).

Cyberpunk Enclosure: A custom 3D-printed case optimized for airflow, ergonomics, and portability.

Hardware Control: Integrated rotary encoder for scrolling through session logs or adjusting system parameters.

🧱 Hardware Requirements

Core Electronics

Part

Recommendation

Purpose

SBC

Raspberry Pi 4 (8GB) or Pi 5

Central processor for OpenClaw and UI

Primary Screen

5" DSI Touchscreen

Main UI/Terminal interface

Secondary Screens

2x 0.96" I2C OLED (SSD1306)

System Stats & AI Persona

Storage

64GB+ MicroSD (Class 10)

OS, OpenClaw database, and skills

Input

Mini Keyboard / Rotary Encoder

Manual interaction and navigation

Power

5V 3A+ USB-C Power Supply

Reliable power for Pi + 3 screens

Mechanical & Cooling

Case: 3D-printed enclosure (PETG recommended for heat resistance).

Cooling: 40mm PWM Fan + Heatsink kit.

Fasteners: M2.5 Screws and brass standoffs.

🚀 Software Stack

Operating System: Raspberry Pi OS 64-bit.

AI Engine: OpenClaw (Native Installation).

Display Drivers: Python 3.x using luma.oled and PIL (Pillow).

Interface Tools: tmux for persistent sessions, btop for system visualization.

📂 Project Structure

├── drivers/             # Python scripts for I2C OLED screens
│   ├── persona.py       # Handles the "AI Face" animations
│   └── stats.py         # Handles system monitoring displays
├── enclosure/           # STL files and 3D design source (Fusion360/Step)
├── skills/              # Custom OpenClaw skills (Financial, DevOps, etc.)
├── config/              # systemd service files to auto-start on boot
└── README.md            # You are here


📝 Setup Goals & Roadmap

Phase 1: The Brain (Software)

[ ] Install Raspberry Pi OS 64-bit.

[ ] Native installation of OpenClaw (curl -fsSL https://openclaw.ai/install.sh | bash).

[ ] Onboard OpenClaw with a primary LLM (Claude 3.5 / Gemini 1.5).

Phase 2: The Senses (Hardware)

[ ] Wire DSI Main Screen.

[ ] Wire dual I2C OLEDs (Configure addresses 0x3C and 0x3D).

[ ] Write Python driver scripts for secondary screens.

Phase 3: The Body (3D Printing)

[ ] Modify/Select 3D model for the enclosure.

[ ] Print components and test-fit electronics.

[ ] Final assembly and cable management.

Phase 4: Intelligence (Skills)

[ ] Integrate OpenClaw "Status" hooks into the Persona OLED.

[ ] Develop custom financial ticker skill for real-time quant data.

"The goal isn't just to build a computer, but to give the AI a home on my desk."
