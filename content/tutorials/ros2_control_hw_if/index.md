+++
date = '2025-01-27T12:14:26-07:00'
draft = false
title = 'Making a ros2_control hardware interface'
coverAlt = "Example concept robot hand interfacing with computer."
coverCaption = "    "
+++

## Intro

{{< lead >}}
Beyond simulation, getting a robot to actually move is where optimism goes to die.
{{< /lead >}}

It turns out its much more complicated than simply publishing messages to `/cmd_vel`.


When I first started writing my own `ros2_control` hardware interfaces, there were technically resources available: thousands of lines of documentation and dozens of "examples". The docs were comprehensive in the same way a phone book is comprehensive: everything was there, but nothing was explained.

<img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExN2Yza2J0Ymh2aWZ0YzQxY3FncXA1emx1c215MmlqZWRmdWhzNmw1YiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l0HlOBZcl7sbV6LnO/giphy.gif" alt="Book with empty pages" width="400"/>

Most guides assumed you already knew:
- Which base class to inherit from
- Why your controller refused to activate
- What `read()` and `write()` were actually called from
- And which parts of the framework had been deprecated *since last week*

Meanwhile, the framework itself was constantly updating, examples went stale quickly, and “*just look at the source*” became the default answer to literally any question.

{{< lead >}}
This is the guide that I wish existed back then.
{{< /lead >}}




### Who's this for?
This is for anyone who's working with robotics hardware (servos, sensors, manipulators) of varying communication protocols and APIs/SDKs. My hope is that one may infer and replicate the results of this guide for any hardware for robotics.

### Following along

<!-- TODO: Add image of URDF file via RVIZ of generic diff drive bot -->

This tutorial follows the development of a **ros2_control** hardware interface for a generic differential drive robot using serial communications. A repository for the full project exists [here](https://github.com/hanskarlo/ros2-serial-hw-interface).

## Prerequisites
### Required knowledge
Comfortability with ROS2 (packages, plugins, launch, lifecycles), C++ (data types, classes, inheritance), and familiarity with real-time compute and control theory.


### Required software
- Ubuntu 24 (Noble)
- ROS2 (Jazzy)
- ros2_control (Jazzy)

Update and install packages:
```bash
sudo apt update && sudo apt upgrade
```

Install the `ros2_control` packages:
```bash
source /opt/ros/jazzy/setup.bash && \
sudo apt install ros2-jazzy-ros2-control && \
sudo apt install ros2-jazzy-ros2-controllers && \
sudo apt install ros2-jazzy-realtime-tools
```

<br>

---

## Understanding ros2_control

### Brief overview
{{< lead >}}
**ros2_control** is a framework for real-time control of robots using ROS 2.
{{< /lead >}}

The [**ros2_control**](https://control.ros.org/jazzy/index.html) framework provides support for several different robots with a myriad of control schemes. This framework essentially bridges your hardware with your higher-level software packages such as **Navigation2** and **MoveIt2**.


### Key components
#### Controller Manager

The **controller manager** as the name implies oversees the controllers and corresponding hardware interfaces for a robot, handling the following: 
- Node **lifecycles** 
- Execution of the **main control loop**
- Load/unload, start/stop controllers dynamically
- Provide interaction with controllers via ROS2 services and parameters


#### Controllers
The **ros2_control** framework provides commonly used controllers that execute control algorithms based on feedback from hardware. Some examples include: 
- A differential drive controller for mobile robots, 
- A joint trajectory controller for articulated/manipulator robots,
- A gripper controller,
- A PID controller,

Just to name a few.


#### Hardware Interfaces
Finally, the **hardware interface** is the software that directly interacts with your robot motor and/or sensor hardware. The hardware interface:

- Reads sensor data (encoder positions, IMU data) and feeds it back into the **ros2_control** framework and/or the ROS2 system
- Receives control commands from higher-level controllers/planners and sends them to the actuator/motor hardware

There are different types of hardware interfaces:
- **Actuators** -- Single degree of freedom devices like motors or servos.
- **Sensors** -- Devices that provide data for odometry, distance sensing, force/torque (IMUs, encoders, force sensors)
- **Systems** -- Robot systems that are composed of multiple components (actuators, sensors, GPIO).


#### The Lifecycle

{{< glightbox src="hw_if_lifecycle.jpg" title="Hardware interface life cycle">}}

{{< alert "circle-info" >}}
Click the image above to get a better look.
{{< /alert >}}

<br>

{{< alert >}}
Note: The `export_state_interfaces()` and `export_command_interfaces()` methods in the configuration state is now deprecated and can be ignored.
{{< /alert >}}

The Hardware Interface class inherits elements of a [Lifecycle Node](https://design.ros2.org/articles/node_lifecycle.html).
Namely, the primary states, the transition states, and the transition callbacks.

Not all states and callbacks have to be managed for all hardware, but at minimum familiarize yourself with the following **states** (and their associated `callback methods`):
- **Unconfigured** `(on_init(), on_cleanup())`,
- **Inactive** `(on_configure(), on_deactivate())`,
- **Finalized** `(on_shutdown())`,
- **Active** `(on_activate())`,

The [**Controller Manager**](#controller-manager) manages the hardware interface states. The user's application code (the hardware interface) invokes the callback methods that will transition the hardware interface to the indicated state.
More info can be found in the [documentation](https://control.ros.org/jazzy/doc/ros2_control/hardware_interface/doc/hardware_components_userdoc.html#lifecycle-of-a-hardware-component).

<br>

---

## Designing the hardware interface

{{< lead >}}
**ros2_control** does not know how to talk to your hardware -- this part's up to you.
{{< /lead >}}


{{< mermaid >}}
flowchart TB
    ros2_control[ros2_control]
    hw_interface[Custom Hardware Interface]
    hardware[Hardware]

    hw_interface -- read --> ros2_control
    ros2_control -- write --> hw_interface

    hw_interface <-->|Serial / CAN / USB / etc.| hardware
{{< /mermaid >}}


What **ros2_control** provides is a framework built on **ros2** and `C++`, composing of generic controllers and `C++` classes to choose from. The process can be boiled down to 3 key steps:
1. Choosing the correct base class
2. Identifying the readable states and writeable commands
3. Planning the communication strategy

### Readable states
The readable states are the state information communicated by the hardware. For example, actuator/servo hardware may be able to communicate its' position, velocity, acceleration, or effort (torque).

### Writeable commands
The writeable commands are the command types that can be sent to the hardware. For example, you may be able to write position, velocity, acceleration, or effort commands to actuator/servo hardware.

### Communication Strategy
`ros2_control` provides a framework for bridging high-level controllers to hardware, but does not know specifically how to communicate with your hardware. Different types of hardware utilize varying communication protocols (Serial (RS485, RS232, UART), CANbus, etc).

These details will be important when implementing the hardware interface software, most notably, the lifecycle callbacks.



### An Example
> [!example]+ Example: 5 DoF Manipulator
>
> <img src="Example5DoFManipulator.png" alt="Concept 5 degree of freedom manipulator robot" width="500"/>
>
> #### The robot
> This example 5 DoF robot manipulator has 5 joint servos, each of which communicate **position, velocity and torque states**.
> Suppose as well that these joints are **position-controlled**, and that they communicate via **CAN**.
>
> #### The base class
> Since we're working with a robot complete with a *system* of motor servos, the class we wish to choose is of type **System**.
> 
> #### Readable states
> The readable states of the robot is the individual joints' states **position, velocity, and torque (effort)**.
>
> #### Writeable commands
> Where the joints are position-controlled, the writeable commands are then **position** commands.
>
> #### Communication strategy
> The manipulator speaks over CAN. In this case, use any `C++` CAN library like [can-utils](https://github.com/linux-can/can-utils) in the hardware interface software (i.e. opening the socket in `on_configure()`, reading joint states in `read()`, sending commands in `write()`, etc) according to the arm's CAN reference manual.
>


<br>

--- 

## The hardware interface class

### Interface types
The [hardware interface types](#hardware-interfaces) need to be determined before writing any code.

- `ActuatorInterface`: For single, independent devices like a motor or servo.
- `SensorInterface`: As the name implies, IMUs, force/torque sensors, encoders, or anything that reports data but does not accept commands.
- `SystemInterface`: For complete robot systems composed of multiple actuators and/or sensors. If your robot has more than one moving part and non-trivial data flow, this is for you.


### Required methods
At minimum, youll need to implement:
- `on_init()`: Typically just for parsing and verifying parameters from the URDF.
- `on_configure()`: Establish communication with the hardware.
- `on_activate()`: Enable hardware, synchronize current hardware state.
- `on_deactiate()`: Disable actuators safely; emergency-stop-adjacent callback.
- `read()`: Read and update hardware state for controllers every control cycle.
- `write()`: Write commands from controllers to hardware every control cycle.

{{< alert "circle-info" >}}
It may help to review the [Lifecycle](#the-lifecycle) diagram.
{{< /alert >}}

>[!code]+ Pseudo-C++ Hardware Interface Implementation
> 
>```cpp
>// A C++-like pseudo-code implementation for a ros2_control hardware interface
>class CANArmHardwareInterface : public hardware_interface::SystemInterface
>{
>// Member Variables
>private:
>    // A dedicated object to handle low-level CAN communication
>    CANCommunicator can_;
>
>    // Configuration from URDF
>    string can_interface_name_;
>    vector<int> joint_can_node_ids_; // e.g., [10, 11, 12, 13, 14]
>
>    // Local storage for hardware states and commands
>    // Sized for 5 joints
>    vector<double> hw_states_position_;
>    vector<double> hw_states_velocity_;
>    vector<double> hw_states_torque_;
>    vector<double> hw_commands_position_;
>
>// Lifecycle Methods
>public:
>    //--- 1. Initialization ---
>    return_type on_init(const HardwareInfo & info)
>    {
>        // Let the base class do its thing
>        if (base.on_init(info) != SUCCESS) return FAILURE;
>
>        // --- Read parameters from the URDF's <ros2_control> tag ---
>        can_interface_name_ = info.hardware_parameters["can_interface_name"];
>        FOR joint IN info.joints:
>            joint_can_node_ids_.push_back(stoi(joint.parameters["node_id"]));
>
>        // --- Resize storage vectors ---
>        hw_states_position_.resize(5, 0.0);
>        hw_states_velocity_.resize(5, 0.0);
>        hw_states_torque_.resize(5, 0.0);
>        hw_commands_position_.resize(5, 0.0);
>
>        return SUCCESS;
>    }
>
>    //--- 2. Configuration ---
>    return_type on_configure(const State & previous_state)
>    {
>        LOG_INFO("Configuring hardware... Attempting to connect to CAN bus.");
>        if (!can_.connect(can_interface_name_, joint_can_node_ids_))
>        {
>            LOG_ERROR("Failed to connect to or configure CAN bus.");
>            return FAILURE;
>        }
>        LOG_INFO("CAN bus connection successful.");
>        return SUCCESS;
>    }
>
>    //--- 3. Activation ---
>    return_type on_activate(const State & previous_state)
>    {
>        LOG_INFO("Activating hardware... Reading initial states and enabling motors.");
>
>        // Read the current state of the robot to prevent jumps
>        this->read(now(), duration());
>
>        // Set initial commands to current state
>        hw_commands_position_ = hw_states_position_;
>
>        // Send a CAN command to enable all motors
>        can_.enable_all_motors();
>
>        LOG_INFO("Hardware activated successfully.");
>        return SUCCESS;
>    }
>
>    //--- 4. Deactivation ---
>    return_type on_deactivate(const State & previous_state)
>    {
>        LOG_INFO("Deactivating hardware... Disabling motors.");
>
>        // Send a CAN command to disable all motors for safety
>        can_.disable_all_motors();
>
>        LOG_INFO("Hardware deactivated successfully.");
>        return SUCCESS;
>    }
>
>    //--- 5. Cleanup ---
>    return_type on_cleanup(const State & previous_state)
>    {
>        LOG_INFO("Cleaning up... Disconnecting from CAN bus.");
>        can_.disconnect();
>        LOG_INFO("Hardware cleaned up.");
>        return SUCCESS;
>    }
>
>// Interface Exporting Methods
>public:
>    //--- Expose what the hardware can REPORT (its state) ---
>    vector<StateInterface> export_state_interfaces()
>    {
>        vector<StateInterface> state_interfaces;
>        FOR i FROM 0 TO 4:
>            state_interfaces.emplace_back("joint" + (i+1), "position", &hw_states_position_[i]);
>            state_interfaces.emplace_back("joint" + (i+1), "velocity", &hw_states_velocity_[i]);
>            state_interfaces.emplace_back("joint" + (i+1), "torque", &hw_states_torque_[i]);
>        return state_interfaces;
>    }
>
>    //--- Expose what the hardware can BE COMMANDED (its commands) ---
>    vector<CommandInterface> export_command_interfaces()
>    {
>        vector<CommandInterface> command_interfaces;
>        FOR i FROM 0 TO 4:
>            command_interfaces.emplace_back("joint" + (i+1), "position", &hw_commands_position_[i]);
>        return command_interfaces;
>    }
>
>// Real-time Loop Methods
>public:
>    //--- Read from hardware ---
>    return_type read(const Time & time, const Duration & period)
>    {
>        // Get the latest data packet from the communicator
>        HardwareStatePacket latest_states = can_.read_all_states();
>
>        // Update local storage
>        FOR i FROM 0 TO 4:
>            hw_states_position_[i] = latest_states.positions[i];
>            hw_states_velocity_[i] = latest_states.velocities[i];
>            hw_states_torque_[i] = latest_states.torques[i];
>
>        return SUCCESS;
>    }
>
>    //--- Write to hardware ---
>    return_type write(const Time & time, const Duration & period)
>    {
>        // Send the latest position commands from the controller to the hardware
>        can_.send_position_commands(hw_commands_position_);
>
>        return SUCCESS;
>    }
>};
>
>```
>
>


<br>

--- 

# Integration with ros2_control
## Controllers `YAML`

{{< lead >}}
Tell **ros2_control** what controllers to load and how they represent your hardware. 
{{< /lead >}}

Controllers are configured via `YAML` files. They typically include:

- The [controller type](https://control.ros.org/rolling/doc/ros2_controllers/doc/controllers_index.html)
    - e.g. Differential drive controller, Joint trajectory controller, etc
- Joint names
    - **Must** match joint names from URDF
- Control parameters
    - e.g. Update rates, joint limits, gains

## Controller plugin

Controllers themselves are [plugins](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Pluginlib.html) that the `ros2_control` framework uses based on how you've told it you're hardware works.

- Controllers operate on **interfaces**, not the hardware directly
- They don't care how data gets to/from hardware, only that the interfaces exist
- Implementation as a plugin allows dynamically swapping between controllers

If your hardware interface exposes the correct state and command interfaces, the controllers will simply function like *plug-and-play*.

<br>

--- 

# Launching via controller manager
## 

{{< lead >}}
Everything comes together when launching the **controller manager**. 
{{< /lead >}}

- It loads your robot description
- Instantiates the hardware interface plugin
- Loads and activates controllers via parameters or services

From here, higher-level systems like **Nav2** or **MoveIt2** interact with controllers, controllers talk to your hardware interface, and finally: your robot *moves*.

> [!CODE]+ Example `ros2` launch (`example.launch.py`)
>
> ```python
> """
> Minimal, headless ros2_control launch file.
> 
> This launch file brings up:
> - robot_state_publisher (URDF -> TF)
> - ros2_control controller manager
> - required controllers (via spawners)
> 
> No RViz, no GUI, no event handlers — just the control pipeline.
> """
> 
> from launch import LaunchDescription
> from launch.actions import DeclareLaunchArgument
> from launch.substitutions import Command, LaunchConfiguration, PathJoinSubstitution
> from launch_ros.actions import Node
> from launch_ros.substitutions import FindPackageShare
> from launch.substitutions import FindExecutable
> 
> 
> def generate_launch_description():
>     # ------------------------------------------------------------------
>     # Assumed workspace & package structure
>     # ------------------------------------------------------------------
>     #
>     # ros2_ws/
>     # └── src/
>     #     ├── my_robot_description/
>     #     │   ├── urdf/
>     #     │   │   └── my_robot.urdf.xacro
>     #     │   └── package.xml
>     #     │
>     #     ├── my_robot_bringup/
>     #     │   ├── launch/
>     #     │   │   └── example.launch.py   <-- this file
>     #     │   ├── config/
>     #     │   │   └── controllers.yaml
>     #     │   └── package.xml
>     #     │
>     #     └── my_robot_hardware/
>     #         ├── src/
>     #         ├── include/
>     #         └── package.xml
>     #
>     # The URDF contains the <ros2_control> tag that references
>     # the hardware interface plugin 
> 
>     # ------------------------------------------------------------------
>     # Robot description (URDF via xacro)
>     # ------------------------------------------------------------------
> 
>     # Generate the robot_description parameter by invoking xacro
>     # at launch time. This allows passing arguments (like mock hardware).
>     robot_description_content = Command(
>         [
>             PathJoinSubstitution([FindExecutable(name="xacro")]),
>             " ",
>             PathJoinSubstitution(
>                 [
>                     FindPackageShare("my_robot_description"),
>                     "urdf",
>                     "my_robot.urdf.xacro",
>                 ]
>             ),
>         ]
>     )
> 
>     robot_description = {
>         "robot_description": robot_description_content
>     }
> 
>     # ------------------------------------------------------------------
>     # Controller configuration
>     # ------------------------------------------------------------------
> 
>     # YAML file that defines which controllers exist and their parameters
>     controllers_yaml = PathJoinSubstitution(
>         [
>             FindPackageShare("my_robot_bringup"),
>             "config",
>             "controllers.yaml",
>         ]
>     )
> 
>     # ------------------------------------------------------------------
>     # Core nodes
>     # ------------------------------------------------------------------
> 
>     # Publishes TF based on joint states coming from ros2_control
>     # This node is required for almost all robots, even headless ones.
>     robot_state_publisher_node = Node(
>         package="robot_state_publisher",
>         executable="robot_state_publisher",
>         parameters=[robot_description],
>         output="screen",
>     )
> 
>     # The heart of ros2_control:
>     # - Loads the hardware interface plugin
>     # - Runs the real-time control loop
>     # - Manages controller lifecycles
>     control_node = Node(
>         package="controller_manager",
>         executable="ros2_control_node",
>         parameters=[robot_description, controllers_yaml],
>         output="screen",
>     )
> 
>     # ------------------------------------------------------------------
>     # Controller spawners
>     # ------------------------------------------------------------------
> 
>     # Publishes /joint_states from hardware state interfaces
>     # This controller is almost always required.
>     joint_state_broadcaster_spawner = Node(
>         package="controller_manager",
>         executable="spawner",
>         arguments=["joint_state_broadcaster"],
>         output="screen",
>     )
> 
>     # Example robot controller (diff drive, joint trajectory, etc.)
>     # The name must match the controller name in controllers.yaml
>     robot_controller_spawner = Node(
>         package="controller_manager",
>         executable="spawner",
>         arguments=[
>             "my_robot_controller",
>             "--param-file",
>             controllers_yaml,
>         ],
>         output="screen",
>     )
> 
>     # ------------------------------------------------------------------
>     # Launch description
>     # ------------------------------------------------------------------
> 
>     return LaunchDescription(
>         [
>             declare_serial_port,
>             robot_state_publisher_node,
>             control_node,
>             joint_state_broadcaster_spawner,
>             robot_controller_spawner,
>         ]
>     )
> 
> ```
>

<br>

--- 

# Extras
 
> [!TIP]+ Passing parameters from launch
> 
> In a real robot, hard coding things like (linux) device paths, baud rates or CAN IDs directly in `C++` is a certain way to regret life choices. Instead, `ros2_control` encourages pushing configuration up into the **URDF/Xacro**, where hardware can cleanly be reconfigured at launch time.
> 
> The flow/hierarchy looks like this:
> 
> ```
> launch file
>   → xacro arguments
>     → <ros2_control> hardware parameters in URDF
>       → parsed by the hardware interface in on_init()
> ```
> 
> #### Declare parameters in launch file
> Below is an example for declaring launch arguments in the launch file:
> ```python
> # example.launch.py
> from launch import LaunchDescription
> from launch.actions import DeclareLaunchArgument, RegisterEventHandler
> from launch.conditions import IfCondition
> from launch.event_handlers import OnProcessExit
> from launch.substitutions import Command, FindExecutable, PathJoinSubstitution, LaunchConfiguration
> from launch_ros.actions import Node
> from launch_ros.substitutions import FindPackageShare
> 
> def generate_launch_description():
>     
>     # Declare arguments
>     declared_arguments = []
>     declared_arguments.append(
>         DeclareLaunchArgument(
>             "baud",
>             default_value=9600,
>             description="Example launch arg for setting serial baud rate.",
>         )
>     )
>     declared_arguments.append(
>         DeclareLaunchArgument(
>             "serial_port",
>             default_value="/dev/ttyS0",
>             description="Example launch arg for setting serial port.",
>         )
>     )
> 
>     # Initialize Arguments
>     baud = LaunchConfiguration("baud")
>     serial_port = LaunchConfiguration("serial_port")
> 
>     # Get URDF/Xacro
>     robot_description_content = Command(
>         [
>             PathJoinSubstitution([FindExecutable(name="xacro")]),
>             " ",
>             PathJoinSubstitution(
>                 [FindPackageShare("example_bringup_package"), "config", "example.urdf.xacro"]
>             ),
>             " ",
>             "baud:=", # Pass baud arg into URDF/Xacro
>             baud,
>             " ",
>             "serial_port:=", # Pass serial_port arg into URDF/Xacro
>             serial_port,
>         ]
>     )
> 
>     # Make robot_description dict for passing into robot_state_pub_node
>     robot_description = {"robot_description": robot_description_content}
> 
>     # ...
> 
>     # Pass robot description content to robot_state_publisher node,
>     # which in turn passes this info to ros2_control
>     robot_state_pub_node = Node(
>         package="robot_state_publisher",
>         executable="robot_state_publisher",
>         output="both",
>         parameters=[robot_description],
>     )
> 
>     # ...
> 
>     nodes = [
>         robot_state_pub_node,
>         # ...
>     ]
> 
>     return LaunchDescription(declared_arguments + nodes)
> ```
> 
> #### Integrate parameters in URDF/Xacro
> 
> 
> ```xml
> <xacro:arg name="serial_port" default="/dev/ttyS0"/>
> <xacro:arg name="baud_rate" default="9600"/>
> 
> <ros2_control name="MyRobotSystem" type="system">
>   <hardware>
>     <plugin>my_robot_hardware/MyHardwareInterface</plugin>
> 
>     <param name="serial_port">${serial_port}</param>
>     <param name="baud_rate">${baud_rate}</param>
>   </hardware>
> 
>   <!-- joints, interfaces, etc -->
> </ros2_control>
> 
> ```
> 
> 
> #### Extracting params in the hardware interface
> Finally, the parameters can be extracted from the URDF/Xacro inside your custom hardware interface `C++` code:
> 
> ```cpp
> hardware_interface::CallbackReturn
> MyHardwareInterface::on_init(const hardware_interface::HardwareInfo & info)
> {
>     // Typical check for verifying URDF/Xacro was parsed
>     if (SystemInterface::on_init(info) != CallbackReturn::SUCCESS)
>     {
>         return CallbackReturn::ERROR;
>     }
> 
>     // `info` will contain parsed info from URDF/Xacro
>     // Obtain parameters from `hardware_parameters` member
>     serial_port_ = info.hardware_parameters.at("serial_port");
>     baud_rate_   = std::stoi(info.hardware_parameters.at("baud_rate"));
> 
> 
>     // Perform other initializations/checks ...
> 
> 
>     return CallbackReturn::SUCCESS;
> }
> ```

> [!TIP]+ Real-time Kernel Integration
> The **ros2_control** framework takes advantage of machines with the **PREEMPT_RT**[^1] patch. On initialization, **ros2_control** nodes will attempt the following:
> 1. Raise the process priority to 50
> 2. Lock the process memory
>
> It's **highly recommended** that you equip your **ROS2**-based machines with real-time capabilities to enable more performant robots.

[^1]: Explanation of the benefits and use cases for a PREEMPT_RT patched kernel are outside the scope of this post and will not be explained here. Check out my [tutorial](../linux-rt-kernel/index.md) on building, installing, and setting up a real-time kernel.