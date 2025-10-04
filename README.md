# ROS 2 Demo Workspace

This repository contains a basic **ROS 2** workspace (`ros2_ws`) demonstrating publisher–subscriber communication using the classic **Talker** and **Listener** example nodes.

---

## 🧩 Overview

This project demonstrates the fundamental concept of **topics** in ROS 2, where:

- A **Talker** node publishes messages (`std_msgs/String`) to a topic.
- A **Listener** node subscribes to that topic and prints the received messages.

The implementation is based on the official ROS 2 demo packages and serves as a foundational test for verifying correct installation and environment setup.

---

## 🛠️ Prerequisites

- **Operating System:** Ubuntu 22.04 or 24.04  
- **ROS 2 Distribution:** Jazzy (or Humble/Foxy)  
- **Required Tools:**  
  - `colcon` build system  
  - `rosdep`  
  - `python3` (installed with ROS 2)

Make sure your ROS 2 environment is sourced before running any ROS 2 command:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash

**Workspace Structure**
ros2_ws/
├── src/
│   └── demo_nodes_py/        # Example talker and listener nodes
├── build/
├── install/
├── log/
└── README.md

⚙️ Setup and Execution
1️⃣ Clone this repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

2️⃣ Build the workspace
cd ~/ros2_ws
colcon build

3️⃣ Source the workspace
source install/setup.bash

4️⃣ Run the Talker node
ros2 run demo_nodes_py talker

5️⃣ Run the Listener node (in another terminal)
ros2 run demo_nodes_py listener


You should see output similar to:

[INFO] [talker]: Publishing: 'Hello World: 1'
[INFO] [listener]: I heard: [Hello World: 1]

🧰 Troubleshooting

If you get errors related to environment setup, re-source your environment:

source /opt/ros/$ROS_DISTRO/setup.bash
source ~/ros2_ws/install/setup.bash


If your build fails, clean the workspace and rebuild:

rm -rf build/ install/ log/
colcon build


If you encounter Python-related permission errors:

sudo apt install python3-colcon-common-extensions

🧾 Example Output

Talker Terminal:

[INFO] [talker]: Publishing: 'Hello World: 5'
[INFO] [talker]: Publishing: 'Hello World: 6'


Listener Terminal:

[INFO] [listener]: I heard: [Hello World: 5]
[INFO] [listener]: I heard: [Hello World: 6]


This confirms that your ROS 2 environment is properly configured and both publisher–subscriber nodes are communicating successfully.

🧑‍💻 Author

Bokono Nathan Benett
Graduate Student – Robotics and Artificial Intelligence
Focus: Sensory and Image-Based Control Strategies for Robotic Manipulators

📜 License

This project is open-source under the MIT License.
