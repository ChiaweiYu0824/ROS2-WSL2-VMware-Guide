# VMware Setup

## Requirements

- Windows on an x86-64 PC with hardware virtualization enabled
- VMware Workstation Pro 17.6.4 (installer provided below)
- Enough free disk space for the downloaded archive and extracted virtual machine (40 GB recommended)

## 1. Download

| File | Size | Download |
| --- | --- | --- |
| `VMware-workstation-full-17.6.4-24832109.exe` | 405 MB | [Download (Google Drive)](https://drive.google.com/file/d/1NR0A3gZtOnbJHnAthPWDiT-0LZCVmV0t/view) |
| `Ubuntu22.04_ROS2_Humble.7z` | 6.90 GB | [Download (Google Drive)](https://drive.google.com/file/d/1FE-lgcDpq2OZMNsEOrMZdjRZVTy5lU1r/view) |

## 2. Install VMware

Run `VMware-workstation-full-17.6.4-24832109.exe` downloaded in Step 1. If VMware Workstation Pro is already installed, skip this step.

The following reference screenshots are from Workstation 17 Player. The Workstation Pro installer may look slightly different.

1. Run the installer and click **Next**.

   <img src="../images/VMware/installer-welcome.png" width="560" alt="Installer welcome">

2. Read and accept the license agreement if you agree to its terms.

   <img src="../images/VMware/installer-license.png" width="560" alt="License agreement">

3. Choose the installation options, then continue through the setup wizard. The enhanced keyboard driver is optional.

   <img src="../images/VMware/installer-options.png" width="560" alt="Installation options">

4. Click **Install**, then **Finish**.

   <img src="../images/VMware/installer-ready.png" width="560" alt="Ready to install">

   <img src="../images/VMware/installer-finish.png" width="560" alt="Installation complete">

5. Restart Windows if prompted.

   <img src="../images/VMware/installer-restart.png" width="420" alt="Restart prompt">

## 3. Extract the Virtual Machine

<img src="../images/VMware/archive-file.png" width="117" alt="Downloaded archive">

Right-click the downloaded `.7z` file and extract it using 7-Zip. Wait until extraction is complete.

<img src="../images/VMware/archive-extract.png" width="320" alt="Extract archive">

![Extraction progress](../images/VMware/archive-progress.png)

Keep the `.vmx` and `.vmdk` files together with the other virtual machine files. Do not open the VM from inside the archive.

## 4. Open VMware

Open VMware Workstation and select **Open a Virtual Machine**, or use `File > Open` in Workstation Pro.

![Open VMware](../images/VMware/vmware-open.png)

Select `Ubuntu 22.04.vmx` in the extracted folder.

![Select the VMX file](../images/VMware/vmware-select-vmx.png)

There is no need to download an Ubuntu ISO or create a new virtual machine.

## 5. Start Ubuntu

Before starting, adjust the VM's memory and CPU settings if needed. For a host with 16 GB RAM, 4–8 GB RAM and 4 virtual CPUs are a reasonable starting point.

Click **Play virtual machine** or **Power On**.

If VMware asks whether the virtual machine was moved or copied, select **I Copied It**.

<img src="../images/VMware/vmware-copied.png" width="351" alt="I Copied It">

The Ubuntu desktop should appear after booting.

![Ubuntu desktop](../images/VMware/vmware-desktop.png)

The Linux username is `ros`. If a login prompt appears, obtain the image password from the maintainer. Change it after signing in with `passwd`.

Open a terminal (`Ctrl+Alt+T`) and build the ROS 2 workspace:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

## 6. Network Configuration (Optional)

For local simulation or internet access, NAT is usually sufficient. To communicate with a physical robot on the same LAN, use a bridged network adapter when the network supports it.

With the VM powered off, open `Virtual Machine Settings > Network Adapter`, select **Bridged**, and enable **Connect at power on**. Choose the host adapter connected to the robot's network if needed.

In Ubuntu, check your network and DDS settings:

```bash
ip -br addr
ip route
printenv | grep -E 'ROS_DOMAIN_ID|RMW_IMPLEMENTATION|CYCLONEDDS_URI|ROS_LOCALHOST_ONLY'
```

Check that the robot and VM can reach each other, use the same `ROS_DOMAIN_ID`, and use the appropriate DDS network interface.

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
