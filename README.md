# lpv_mpc_uav
Linear Parameter Varying Model-Based Predictive Trajectory Tracking Control of Quadrotor
________________________________________
📌 Overview
This repository contains the implementation of lpv_mpc_uav, developed to address LPV modeling of a constrained MPC formulation for attitude control of F450 Quadrotor.
Key Features
•	Feature 1: Cascaded control of UAV, inner loop – attitude control and outer loop – position control.
•	Feature 2: Position control – state feedback linearization and attitude control – MPC.
•	Feature 3: F450 Quadrotor dynamics.
•	Feature 4: Choose from five different trajectories.
•	Feature 5: Input plot, State plot, Trajectory plot.
________________________________________
📂 Repository Structure
lpv_mpc_uav/
├── initial_constants.m/    # F450 Quadrotor parameter and other configuration
├── LPV_cont_discrete.m/    # Discretized model
├── MAIN_LPV_MPC_drone.m/   # Main code (run this file)
├── MPC_simplification/     # MPC configuration
├── nonlinear_drone_model/  # F450 Quadrotor dynamics
├── pos_controller.m/       # Position control configuration
├── trajectory_generator.m/ # Choose from 5 trajectories
├── README.md               # documentation
________________________________________
⚙️ Requirements
Software Dependencies
•	Operating System: Ubuntu / Windows / macOS
•	Programming Language: MATLAB / Python / C++
•	Framework: ROS / ROS2
•	Simulator: Gazebo
•	Additional Libraries:
o	Casadi
o	Cvxgen
Hardware Requirements
•	CPU: i7-10510U @ 1.8 GHz
________________________________________
🚀 Installation
1. Clone the Repository
git clone https://github.com/palsayan1992/lpv_mpc_uav.git
cd lpv_mpc_uav
2. Install Dependencies
For Python-based projects:
pip install -r requirements.txt
For ROS-based projects:
sudo apt update
sudo apt install ros-noetic-desktop-full
Install any additional dependencies as required.
3. Build the Project
For a ROS catkin workspace:
cd ~/catkin_ws
catkin_make
source devel/setup.bash
For other environments, follow the corresponding build instructions.
________________________________________
▶️ Usage
Run the Project
For MATLAB-based projects:
Clone GitHub repo > Check folder path > Run main source-code
For Python-based projects:
python3 scripts/main.py
For ROS-based projects:
roslaunch package_name launch_file.launch
Configuration
You can modify the configurations in the initial_constants.m directory to specify:
•	Quadrotor parameters, dynamics and Trajectory
•	Position and Attitude control parameters and Weight matrices
________________________________________
📊 Results
Metrics
    Algorithm	    Horizon	          RMSE	                    IAE
		                       ϕ(rad)	 θ(rad)  ψ(rad)	 ϕ(rad)  θ(rad)	  ψ(rad)
LPV-MPC(proposed)	  15	   0.0101	 0.0077	 0.0022	 0.0011	 0.00088	0.000265
	                  10	   0.0106	 0.0082	 0.0026	 0.0015	  0.001	  0.000273
Visualization
<img width="1148" height="606" alt="image" src="https://github.com/user-attachments/assets/d67984d7-2b93-4605-b88a-07da8a0393c8" />

________________________________________
📖 Methodology
The proposed framework consists of the following stages:
1.	Input Acquisition: Collection of sensor data or input information.
2.	Processing: Feature extraction, estimation, or perception.
3.	Algorithm Execution: Implementation of the proposed method.
4.	Optimization: Refinement of the solution using the selected optimization strategy.
5.	Evaluation: Performance assessment using RMSE, IAE, VAR.
________________________________________
📚 Publications
If this repository is associated with any research publication, please cite the following:

S. Pal and A. K. Deb, "Linear Parameter Varying Model-Based Predictive Trajectory Tracking Control of Quadrotor," 2024 11th International Conference on Signal Processing and Integrated Networks (SPIN), Noida, India, 2024, pp. 193-198, doi: 10.1109/SPIN60856.2024.10511643.
________________________________________
🤝 Contributions
Contributions, suggestions, and bug reports are welcome.
To contribute:
1.	Fork this repository.
2.	Create a new feature branch.
3.	Commit your changes.
4.	Submit a Pull Request.
________________________________________
🐛 Issues
If you encounter any bugs or have feature requests, please open an issue in the GitHub Issues section.
________________________________________
📜 License
This project is licensed under the MIT License.
________________________________________
👨💻 Author
Sayan Pal
•	GitHub: @palsayan1992
•	Email: palsayan.bec@gmail.com
________________________________________
Acknowledgements
We acknowledge the contributions of the open-source community and the developers of the libraries, frameworks, and tools used in this project. If you find this useful, please consider giving it a ⭐ on GitHub.
________________________________________

