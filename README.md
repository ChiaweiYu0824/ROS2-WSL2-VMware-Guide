# ROS2 WSL2 / VMware Guide

Ubuntu 22.04 environments with ROS 2 Humble preinstalled for x86-64 Windows PCs.

## Getting Started

Choose the environment that works best for your PC.

| WSL2 | VMware |
| :---: | :---: |
| <img src="./images/WSL2/vscode-wsl-connected.png" width="440" alt="VS Code connected to WSL2"> | <img src="./images/VMware/vmware-desktop.png" width="440" alt="Ubuntu desktop in VMware"> |
| VS Code connected to WSL2 | Full Ubuntu desktop in VMware |
| **[Get Started](./WSL2/README.md)** | **[Get Started](./VMware/README.md)** |

## System Requirements

- Windows 11 (x86-64)
- Hardware virtualization enabled
- Host RAM: 8 GB or more (16 GB recommended for simulation)

## Default Login

Both WSL2 and VMware use the same default login credentials.

| Item | Value |
| :--- | :--- |
| Username | `ros` |
| Password | `password` |
| Hostname | `PC` |
| Terminal | `ros@PC` |

The default password is also used for `sudo`.

> **Note:** For security, change the default password using `passwd` after installation.

## Comparison

| Feature | WSL2 | VMware |
| :--- | :--- | :--- |
| Download Size | 1.16 GB | 6.90 GB |
| Environment | Linux terminal and GUI apps (WSLg) | Full Ubuntu desktop |
| Resource Usage | Generally lighter | Generally higher |
| GPU Support | GPU acceleration (CUDA / GPU-PV) | Virtual 3D acceleration |
| Networking | NAT / Mirrored | NAT / Bridged |
| Best For | ROS 2 development and simulation | Desktop use and robot hardware integration |

Both support ROS 2 simulation and physical robot communication with appropriate network and DDS configuration. Mirrored networking requires Windows 11 22H2 or later.

## Included Software

- Ubuntu 22.04 LTS
- ROS 2 Humble
- Visual Studio Code 
- Gazebo Classic 11
- RViz2
- Cyclone DDS
- SLAM Toolbox and ROS 2 development tools (availability may vary by image)

## AMR Simulation

For robot simulation, mapping, and navigation, see [AMR Navigation Module Simulation](https://github.com/ChiaweiYu0824/AMR-Navigation-Module-Simulation).
