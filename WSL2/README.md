# WSL2 Setup

## Requirements

- Windows 11 on an x86-64 PC (Windows 11 22H2 or later for mirrored networking)
- Hardware virtualization enabled

## 1. Download

| File | Size | Download |
| --- | --- | --- |
| `Ubuntu22.04_ROS2_Humble.7z` | 1.16 GB | [Download (Google Drive)](https://drive.google.com/file/d/1KTIYJ3BV0geFnNkA8AniKyC0EHa4ahFw/view) |

Extract the archive to obtain `Ubuntu22.04_ROS2_Humble.tar`. Google Drive may ask for download confirmation because of the file size.

![Extract the archive](../images/WSL2/extract-archive.png)

## 2. Install WSL2

Open PowerShell as Administrator:

<img src="../images/WSL2/powershell.png" width="350" alt="Windows PowerShell">

```powershell
wsl --install --no-distribution
```

Restart Windows if prompted. If WSL2 is already installed, skip the installation command.

```powershell
wsl --update
wsl --status
wsl --version
wsl -l -v
```

![Check WSL status](../images/WSL2/wsl-status.png)

## 3. Import Ubuntu

Open PowerShell in the folder containing `Ubuntu22.04_ROS2_Humble.tar`.

> If `Ubuntu-22.04` already exists in `wsl -l -v`, use a different distribution name and a separate, empty installation directory.
> 
Create a directory at `C:\WSL\Ubuntu-22.04`.

```powershell
mkdir C:\WSL\Ubuntu-22.04
```

![Create the installation directory](../images/WSL2/create-directory.png)

This command imports the preconfigured Ubuntu 22.04 environment with ROS 2 Humble into WSL2.

```powershell
wsl --import Ubuntu-22.04 C:\WSL\Ubuntu-22.04 .\Ubuntu22.04_ROS2_Humble.tar --version 2
```

Replace `.\Ubuntu22.04_ROS2_Humble.tar` with the path to your extracted `.tar` file if it is in a different folder.

![Import Ubuntu](../images/WSL2/import-ubuntu.png)

> The archive already contains Ubuntu and ROS 2.

## 4. Start Ubuntu

```powershell
wsl -d Ubuntu-22.04
```

![Start Ubuntu](../images/WSL2/start-ubuntu.png)

In Ubuntu:

```bash
cd ~
whoami
echo $ROS_DISTRO
ls -la ~/ros2_ws/src
```

![Verify ROS 2](../images/WSL2/verify-ros.png)

The Linux username is `ros`. Use the default credentials listed in the main README. Change the default password using `passwd`.

The ROS distribution is `humble`. The workspace may contain `ros_tutorials`; install the AMR packages separately.

Build the ROS 2 workspace:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

Use `exit` to leave an Ubuntu shell. To stop all WSL distributions, save your work first and run `wsl --shutdown` in PowerShell.

## 5. WSL2 Network Configuration

This step is useful when communicating with a physical robot over the local network. Mirrored networking requires Windows 11 22H2 or later.

Open the Windows WSL configuration file from PowerShell:

```powershell
notepad "$env:USERPROFILE\.wslconfig"
```

Add or update the following settings:

```ini
[wsl2]
memory=8GB
processors=4
networkingMode=mirrored
autoProxy=true
```

Adjust the memory and CPU values to suit your PC. If the file already has a `[wsl2]` section, merge the settings instead of adding another section. This file applies to all WSL2 distributions.

Save your WSL work, then run:

```powershell
wsl --update
wsl --shutdown
wsl -d Ubuntu-22.04
```

Check the network mode and IP addresses in Ubuntu:

```bash
wslinfo --networking-mode
hostname -I
ip -br addr
```

Expected network mode: `mirrored`.

### Hyper-V Firewall (Optional)

If ROS 2 discovery is blocked, check your Windows and Hyper-V firewall rules. On a trusted, isolated lab network, the following broad inbound rule can be used for troubleshooting from an Administrator PowerShell:

```powershell
Set-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -DefaultInboundAction Allow
```

This allows inbound traffic broadly for WSL. Do not use it on untrusted networks; prefer rules limited to the required traffic and sources. Restore the previous firewall setting after testing.

### DDS

Check the ROS 2 communication settings in Ubuntu:

```bash
printenv | grep -E 'ROS_DOMAIN_ID|RMW_IMPLEMENTATION|CYCLONEDDS_URI|ROS_LOCALHOST_ONLY'
```

When connecting to a physical robot, use the same `ROS_DOMAIN_ID` on both devices and check that DDS is using the intended network interface. Mirrored networking alone does not guarantee DDS communication.

## 6. VS Code (Optional)

Install [VS Code](https://code.visualstudio.com/) on Windows. Open Extensions (`Ctrl+Shift+X`) and install **WSL** by Microsoft.

<img src="../images/WSL2/vscode-wsl-extension.png" width="320" alt="WSL extension">

Press `Ctrl+Shift+P`, choose `WSL: Connect to WSL using Distro`, and select `Ubuntu-22.04`.

![Connect to WSL](../images/WSL2/vscode-wsl-connect.png)

The lower-left corner should show the connected WSL distribution.

![Connected to WSL](../images/WSL2/vscode-wsl-connected.png)

Open `/home/ros/ros2_ws` (create it if needed), or run the following from Ubuntu:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
code .
```

Install Python, Pylance, and any ROS 2 extensions you need in the WSL environment.

<img src="../images/WSL2/vscode-extensions.png" width="320" alt="Example development extensions">

## Test ROS 2

Open an Ubuntu terminal and check the ROS distribution:

```bash
echo $ROS_DISTRO
```

Expected output: `humble`.

In two separate Ubuntu terminals, run:

```bash
ros2 run demo_nodes_cpp talker
```

```bash
ros2 run demo_nodes_cpp listener
```

The listener should receive messages from the talker. Press `Ctrl+C` in both terminals to stop the nodes.

To test the GUI, run one of the following:

```bash
rviz2
```

```bash
ros2 launch gazebo_ros gazebo.launch.py
```

If ROS 2 commands are not found, run `source /opt/ros/humble/setup.bash`.

## AMR Simulation

Continue with the [AMR Navigation Module Simulation](https://github.com/ChiaweiYu0824/AMR-Navigation-Module-Simulation) guide to download and build the AMR packages.

[Back to home](../README.md)
