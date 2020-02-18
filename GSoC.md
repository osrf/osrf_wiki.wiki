# Overview
This document describes a list of potential ideas created for the [2020 Google Summer of Code](https://summerofcode.withgoogle.com/). However, the ideas are open to everyone with interest on collaborating, and OSRF is open to new ideas. Feel free to use our application template below to request your interest in some of the projects. If you would like to suggest new projects please message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

The following list shows a set of ideas that can extend the functionality of some of the open source projects led by OSRF. The ideas are organized into three main projects: Simulation ([Gazebo](http://gazebosim.org/) / [Ignition](https://ignitionrobotics.org)), [ROS](http://ros.org) and [MoveIt!](http://moveit.ros.org/).

**Gazebo** is a multi-robot simulator for outdoor environments. It is capable of simulating a population of robots, sensors and objects, but does so in a three-dimensional world. It generates both realistic sensor feedback and interactions between physically plausible objects.

**Ignition** is a new simulation framework that started as a refactor of Gazebo's source code, breaking it into smaller reusable libraries and making them more powerful and flexible in the process. Like Gazebo, it simulates robots equipped with sensors and controllers, as well as the surrounding environment.

**ROS** (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

**MoveIt!** is state of the art software for mobile manipulation, incorporating the latest advances in motion planning, manipulation, 3D perception, kinematics, control and navigation. It provides an easy-to-use platform for developing advanced robotics applications, evaluating new robot designs and building integrated robotics products for industrial, commercial, R&D and other domains.

The link between all projects is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

# Simulation projects list

For a general introduction on how to start contributing to Gazebo and Ignition, check out the [guided tutorials](http://gazebosim.org/tutorials?cat=guided_a&tut=guided_a1)! If you have any technical questions feel free to ask them at [Gazebo Answers](http://answers.gazebosim.org) or message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

### Gazebo visual plugin for RobotX competition
 * List of prerequisites: Linux, mercurial
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Brian Bingham, Carlos Agüero
 * Detailed description: This project involves implementing a GUI plugin for the [VRX](https://bitbucket.org/osrf/vrx) (Virtual RobotX) project. The GUI plugin will overlay over the Gazebo rendering window and will show interesting details of the current mission. Example of these details could be the current task, number of points, penalties, as well as other visual details useful for debugging.

### Gazebo Developers Tool

 * List of prerequisites: Linux, mercurial, software design, docker
 * Description of programming skills: python (medium-high level)
 * Difficulty level: Medium
 * List of potential mentors: Jose Luis Rivero
 * Detailed description: The project consists on the creation of a command line utility that allows Gazebo/Developers and users and easy access to a working environment for developing Gazebo (a complex application with many dependencies, different supported versions in different platforms, interactions with other frameworks, use of GPU, ...). The idea would be to use virtualization (docker) to provide to the user a ready to go environment for developing or testing.

### The big gazebo documentation index

 * List of prerequisites: mercurial, knowledge of robotics concepts
 * Description of programming skills: HTML/CSS/Javascript, web frameworks
 * List of potential mentors: José Luis Rivero
 * Detailed Description: the gazebo project has a [good documentation section](http://gazebosim.org/tutorials) which includes dedicated tutorials to cover specific user actions and Guided tutorials for beginner or intermediate users. Gazebo also has a [QA site](http://answers.gazebosim.org) which is used by the community to document specific issues or ask for help. When users look for specific topics in search engines links can lead to gazebo tutorials, gazebo tutorials specific section, gazebo answers, ros answers, github sites, doxygen documentations, external blogs, etc. 

   The idea of the project is to create a big documentation index that can be use as main reference to look for all gazebo specific topics and find quick links to different places where the relevant information is hosted. This does not try to replace our categorize or guided tutorials indexes but give another way to quickly access to documentation, specially generating pages that can be search using browser quicksearch mechanism. The community should have an easy way to edit or propose changes or new links to the site leading to a collaborative maintenance.

   There is a [minimal web stub](http://packages.osrfoundation.org/gz_big_index/) implementing part of the idea.

### Sensor data visualization 

 * List of prerequisites: Linux, mercurial, basic computer graphics knowledge
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Ian Chen, Alejandro Hernández
 * Detailed description: The rendering component of Gazebo has been moved to its own library, [Ignition Rendering](https://bitbucket.org/ignitionrobotics/ign-rendering), and is now part of the [Ignition Robotics](https://ignitionrobotics.org) project. The works involves porting a list of sensor visualization features from Gazebo to Ignition Rendering. These include laser, sonar, wrench, contact visuals and more. The student will create these visuals in Ignition Rendering as loadable plugins, implement any features needed to create these visualizations, and demonstrate the results using simulated sensor data generated by Ignition Sensors.

### Add support for loading more mesh formats in Gazebo

 * List of prerequisites: Linux, mercurial
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Ian Chen
 * Detailed description: Gazebo currently supports loading collada, obj, and stl mesh files. The goal of this project is to scope of this project is to extend the mesh loader to support other popular mesh formats like glTF2 and FBX. The scope includes first evaluating alternative open source mesh loading libraries out there (e.g. assimp), and determining the best path forward to adding the new mesh loading capability into Gazebo. The student will write unit and integration tests for the new features added, and create a sample world demonstrating loading of various mesh formats.

### RVIZ based on Ignition Rendering Library
 * List of prerequisites: Experience with Linux, rendering, version control and interest in robotics
 * Description of programming skills: C++, Git
 * Difficulty level: High
 * List of potential mentors: Alejandro Hernández
 * Detailed description: [Ignition](https://ignitionrobotics.org/) is the new generation of the Gazebo simulator. It is a refactor of Gazebo's source code, breaking it into smaller reusable libraries and making them more powerful and flexible in the process. [RVIZ](http://wiki.ros.org/rviz) is a 3D visualization environment for robots using ROS. An ideal candidate would be willing to create a prototype of rviz using [Ignition rendenring library](https://ignitionrobotics.org/api/rendering/3.0/index.html).

### Plotting UI for Ignition

* List of prerequisites: Experience with Linux and version control
* Description of programming skills: C++, QML
* Difficulty level: Medium
* List of potential mentors: Louise Poubel, Claire Wang
* Detailed description: [Ignition](https://ignitionrobotics.org/libs/gazebo) is the new generation of the [Gazebo](http://gazebosim.org/) simulator. It is a refactor of Gazebo's source code, breaking it into smaller reusable libraries and making them more powerful and flexible in the process. This project is about adding a plot tool to Ignition, similar to [Gazebo's](https://www.youtube.com/watch?v=G5qBaEXpkvE), so users can visualize various types of data coming from simulation. During the migration from Ignition, the GUI source code has been completely refactored to use [QML](https://doc.qt.io/qt-5/qtqml-index.html) instead of `QWidgets`, so the work will involve writing a new [Ignition GUI](https://ignitionrobotics.org/libs/gui) plugin from scratch, using a library such as [QML's QtCharts](https://doc.qt.io/qt-5/qtcharts-qmlmodule.html).

### Meshes to Gazebo
* List of prerequisites: Computer Graphics and simulation, 3D Softwares (such as Blender)
* Description of programming skills: Python
* List of potential mentors: Roselle Carmen
* Detailed Description: To introduce and set up an interface for artists to contribute more artistic assets for Gazebo, Ignition and general open source robotics. There is a [simple script](https://github.com/iamironcat/models_to_sdf) which exports assets done by artists into a Gazebo supported format. It currently uses a console input and long command lines. The idea is to improve on this script and make it more user-friendly for artists. There exists a [blender to gazebo](https://github.com/iamironcat/blender-gazebo) version of that script which does more of what an artist needs to get their assets working for Gazebo. The student may use them as a reference and work with artists to understand how can they further bridge the gap.

### Gazebo tactile sensor plugin
* List of prerequisites: Linux
* Description of programming skills: C++
* Difficulty level: Medium-high
* List of potential mentors: Mabel Zhang
* Detailed description: This project consists of simulating a more realistic tactile sensor plugin for Gazebo, beyond Boolean and point contact sensing prevalent in existing simulations. This type of sensing is helpful for contact-based perception and control in manipulation and locomotion. While all existing simulations consider only a single point, this simulated sensor would be able to natively consider a local area of contact and depress the area near the center of contact according to some fall-off. Consulting data sheets and profiles of real tactile sensors will be required. The simulated sensor should be able to be analyzed and compared to a real sensor. This will serve as a foundation and proof of concept for implementing more realistic tactile sensors for data collection in simulation. There is flexibility to be exploratory in the implementation method, since few such simulated sensors exist. The sensor could be in Gazebo or Ignition.

### Demos for Ignition knowledge base
* List of prerequisites: Linux and version control
* Description of programming skills: C++
* Difficulty level: Medium-novice
* List of potential mentors: Louise Poubel, Marya Belanger
* Detailed description: The plan moving forward for [Ignition documentation](https://ignitionrobotics.org/docs) is to produce a wide breadth of demos covering the key features of Ignition. Each demo will be accompanied by tutorials that elaborate on those features in depth by allowing users to recreate the demo. The student will create several demos, starting with easy beginner concepts like Turtlebot and moving on with increasingly complex topics that showcase Ignition’s capabilities. The student can take liberties with the content covered and the design of the demos, while keeping in mind that they have to be clear and concise teaching devices. The work will involve writing C++ plugins, SDF files, potentially ROS (1 and 2) code, and maybe even fixing bugs in Ignition.


# MoveIt! Projects

### TrajOpt Integration and Related Work on Trajectory Optimization Methods

- List of prerequisites: ROS, some motion planning background
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Omid Heidari
- Detailed description: TrajOpt is a motion planning framework from UC Berkeley for generating robot trajectories by local optimization. Integration of TrajOpt into the MoveIt framework would require API changes to how MoveIt stores and accesses information about the kinematic chain and changes to the MoveIt collision checking API to support integration with the Bullet collision checker for convex to convex contact checking.

  Some initial work was performed by Omid Heidari during an internship at PickNik in 2019, but more work is needed to cleanly integrate the framework with MoveIt. The collision checking interface for MoveIt has changed significantly. Implementing a collision cost using this unified interface for collision checking backends is one of the major remaining issues.

  MoveIt also contains implementations of other trajectory optimization methods: STOMP and CHOMP. These implementations all contain their own way of computing trajectory, but share a lot of common ideas, such as using a signed distance field to compute collision cost. Refactoring this code to use common code for the same ideas would help in making the code more maintainable. It is also a first step to making it possible to provide callback hooks for a user-configurable trajectory cost function that can be used with any of the trajectory optimization methods, which is currently not possible.

### Creation of a Standard Benchmark Suite for Evaluating MoveIt Performance

- List of prerequisites: ROS, some motion planning background
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Felix von Drigalski, Mark Moll, Henning Kayser
- Detailed description: The idea is to identify a number of standard tasks at varying levels of difficulty that can be achieved with several robots for which a MoveIt configuration is available. Tasks can range from simply reaching for a particular goal position in a relatively uncluttered space to picking and placing items from cluttered shelves.

  Once a standard benchmark has been established, subsequent work can focus on running the benchmark suite as part of a continuous integration suite. Additional work can be done on tuning hyperparameter settings that will lead to better overall performance.

### MoveIt 2 Tutorials

- List of prerequisites: ROS, some motion planning background
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Mike Lautman, Mark Moll
- Detailed description: One of the reasons MoveIt is so popular is that the tutorials make it very easy to get started. MoveIt 2 beta will be released in February and the tutorials needs to be updated for this new version.

### Add Support for MoveIt Task Constructor to MoveIt 2

- List of prerequisites: ROS, some motion planning background
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Robert Haschke, Henning Kayser
- Detailed description: The [MoveIt Task Constructor](https://ros-planning.github.io/moveit_tutorials/doc/moveit_task_constructor/moveit_task_constructor_tutorial.html) framework provides a flexible and transparent way to define and plan actions that consist of multiple interdependent subtasks. It draws on the planning capabilities of MoveIt to solve individual subproblems in black-box planning stages. Porting this MoveIt 2 may also include porting MoveIt 1's MoveGroup interface to MoveIt 2.

### Improved Integration with ROS-Controls and Controller Switching

- List of prerequisites: ROS, some background in control theory
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Andy Zelenak 
- Detailed description: Utilize low-level controller switching (position/velocity/force-torque) during execution of MoveIt plans. Improve the [ROSControlInterface plugin](https://github.com/ros-planning/moveit/tree/melodic-devel/moveit_plugins/moveit_ros_control_interface). Documentation on how to combine the components.

### Improve MoveIt Grasps Library

- List of prerequisites: ROS, some motion planning background
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Mike Lautman
- Detailed description: MoveIt has long lacked a good grasping library for generating candidate object grasps for manipulation. With the release of [MoveIt Grasps](https://github.com/PickNikRobotics/moveit_grasps/), we are working to fill this gap. Although MoveIt Grasps is a big step up from the pick-and-place pipeline, it is far from perfect. Improvements to MoveIt grasps could include:
  - Integration with a machine-learning-based grasp generator and/or grasp scoring package such as the [Grasp Pose Detection](https://github.com/atenpas/gpd) package or Intel's [ROS 2 Grasp Library](https://github.com/intel/ros2_grasp_library).
  - Improve tutorials and documentation for grasping in MoveIt
  - Improve test coverage, especially for grasp generation

### Cartesian Planning improvements

- List of prerequisites: ROS, good motion planning background
- Description of programming skills: C++
- Difficulty level: High
- List of potential mentors: Mark Moll, Dave Coleman
- Detailed description: The default cartesian planner in MoveIt is naive and has enormous room for improvement. Improvements to the Cartesian planner could include:

  - Integration with [OMPL's constrained planning capabilities](http://ompl.kavrakilab.org/constrainedPlanning.html). (Constrained planning can be thought of as a generalized notion of Cartesian planning.) This requires translating end effector constraints into a callback constraint function that can be passed to OMPL. Using the Jacobian, it should be possible to create an analytic derivative of this constraint function, which can be used to speed up constrained planning.
  - Moving the Cartesian planner out of [RobotState](https://github.com/ros-planning/moveit/blob/0ba091ce1faf6e11896fd0d06bea8234cf642ca3/moveit_core/robot_state/include/moveit/robot_state/robot_state.h#L1129) and into a more appropriate location eg: [moveit_planners](https://github.com/ros-planning/moveit/tree/master/moveit_planners).
  - Integration with [Descartes](https://github.com/ros-industrial-consortium/descartes).
  - Fix the long standing [orientation constraint joint flip bug](https://github.com/ros-planning/moveit/issues/562) in free-space planning.

### On-the-fly robot reconfiguration and scene graph support

- List of prerequisites: ROS
- Description of programming skills: C++
- Difficulty level: Medium to High
- List of potential mentors: Felix von Drigalski
- Detailed description: The planning scene in MoveIt is currently represented as a flat list of transforms from the origin. In this project, the planning scene should be extended with a scene graph or kinematic tree, so that it allows e.g. the dynamic attachment or removal of a hand to a robot arm, or picking up a board with other items attached to it.

  This feature was implemented in [Tesseract](https://github.com/ros-industrial-consortium/tesseract), which can serve as a blueprint for parts of this project. Additionally, [TMKit](https://github.com/kavrakilab/tmkit.git) also implements this feature, but doesn't include ROS support.

### Improve Warehouse Support

- List of prerequisites: ROS
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Henning Kayser
- Detailed description: MoveIt supports storing Constraints, PlanningScenes and RobotStates in a database, termed "warehouse" within MoveIt. This interface was recently changed to support plugins, but currently there are no plugins available that compile/work with a standard linux distribution out of the box.

  - Implementation of a warehouse-plugin that works with a standard database system that is supported in major Linux distributions
  - Create tutorials and example code that demonstrates how to use the warehouse interface

### MoveIt-OMPL Planning Interface

- List of prerequisites: ROS, some motion planning background
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Mark Moll
- Detailed description: Currently, MoveIt supports the OMPL planning library via a C++ based binding system in the package `ompl_interface`. This should be deprecated in favor of a plugin-based system, that eases configuration of different planners within OMPL. In effect, the plugin allows new planning algorithms derived from the abstract Planner API in OMPL to be loaded via a yaml file. It also allows users to easily create new planning configurations for existing planning algorithms in OMPL via such a yaml. Most of the work for this is already done and has been used extensively in the latest versions. This is a great project for someone who wants to better understand the connection between MoveIt And OMPL.

  - More information can be found [here](https://github.com/ros-planning/moveit/issues/117)
  - The new system needs to be documented in tutorials
  - It would be nice if, as a proof of concept, some additional basic planning algorithms could be implemented as a plugin. Ideally, this would include at least one algorithm that is not sampling-based, just to demonstrate that this can be done

### Mobile Base Integration

- List of prerequisites: ROS, some motion planning background
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Nathan Brooks
- Detailed description: The goal is to provide a standard way for integrating mobile base into move group that typically handles arms. While there's a non-standard way to incorporate holonomic drive that requires modifying your robot model ([example](https://groups.google.com/forum/#%21searchin/moveit-users/virtual$20base/moveit-users/G7vG7r23YzI/vpMUoa1hza4J)), customization your robot package for such a common functionality is not ideal at all. We also extend to cover non-holonomic drive robots. This is [an FAQ](https://github.com/ros-planning/moveit/issues/375) among MoveIt users.
# ROS 2 Projects

### Support creating Windows packages for ROS 2 / ament in Bloom

* List of prerequisites: CMake, Windows
* Description of programming skills: Python
* Difficulty level: Medium
* List of potential mentors: Scott Logan, Steven! Ragnarök
* Detailed description: [Bloom](https://github.com/ros-infrastructure/bloom) is the release creation tool for the ROS ecosystem. From a standard package manifest format bloom can generate debian or rpm metadata for building binary packages on different Linux distributions. In order to bring support for modular binary packages Windows and possible future target platforms (Formulae for Homebrew, PKGBUILDs for Arch Linux, etc) we've come up with a refactoring plan for Bloom which the participant will be implementing and iterating on. The project will be carried out in three phases:
  * Create a proof of concept generating Vcpkg ports or Chocolatey packages for ROS 2, borrowing code from the existing support for Debian.
  * Refactor Bloom internals to re-use distribution agnostic functionality between all distribution generators.
  * Integrate the proof of concept work into the refactored mainline.
  * If time allows, implement generators for additional platforms.

### Integrating Bloom and Superflore

* List of prerequisites: Familiarity with ROS rosdep and rosdistro databases. Some experience with OpenEmbedded, Gentoo, or Debian packaging for validating results.
* Description of programming skills: Python
* Difficulty level: Novice
* List of potential mentors: Scott Logan, Steven! Ragnarök, Tully Foote
* Detailed description: [Bloom](https://github.com/ros-infrastructure/bloom) is the release creation tool for the ROS ecosystem and [Superflore](https://github.com/ros-infrastructure/superflore) is a tool which creates release data for platforms without official bloom support. Although they share responsibilities there is currently no code shared between the two projects. A participant in this project would migrate the individual template generation code for superflore's supported platforms to Bloom, and then extend bloom so that it's template generation is accessible via an ergonomic Python API which can be used from Superflore. At the end of the project both Bloom and Superflore will support creating releases for the union of platforms previously supported by each tool individually while sharing much of the functionality.

### Configuration management / scripted provisioning of MacOS and Windows hosts for ROS 2 infrastructure

* List of prerequisites: Experience administering Mac or Windows computers
* Description of programming skills: Chef or Ruby
* Difficulty level: Novice
* List of potential mentors: Steven! Ragnarök
* Detailed description: The ROS 2 team utilizes continuous integration to ensure we maintain compatibility on our supported platforms Ubuntu Linux, macOS, and Windows. Our Linux hosts make heavy use of containers to test different releases in isolation but for other platforms new machines are provisioned by hand. Which makes both re-imaging and updating machines a laborious process. A participant in this project will work on creating [Chef](https://chef.io) recipes to automate the configuration of fresh macOS and Windows machines to comply with our [ROS 2 Developer](https://index.ros.org/doc/ros2/Installation/#building-from-source) source installation instructions and Jenkins agent configuration. This is an excellent project for any candidate who has an interest in system operations, DevOps, or infrastructure development.

# RMF Projects

### Robotics Middleware Framework running scenarios

* List of prerequisites: Experience with ROS2, Ignition-gazebo, and Linux
* Description of programming skills: C++, Python, Blender
* Difficulty level: Medium
* List of potential mentors: Marco A. Gutierrez
* Detailed description: The Robotics Middleware Framework (RMF) is an open source software that provides a means to manage different sets or fleets of robots from different vendors withing a certain infrastructure. Specifically the [rmf_core](https://github.com/osrf/rmf_core) packages provide the centralized functions of the Robotics Middleware Framework (RMF). These include task queuing, conflict-free resource scheduling, utilities to help create robot fleet adapters, and so on. 
Initial runs of RMF have been done in [hospital infrastructures](https://vimeo.com/378682748) however there is a lack of scenarios that can be currently run by users. The aim of this task is to provide those different scenarios so they can be used and tested with RMF. Several scenarios will have to be created in ignition-gazebo that represent real use cases of RMF (i.e. hotels, warehouses...). A set up of test executions showcasing the usages of the different scenarios will need to be created along with some the step by step tutorials that will enable people to discover of what this system is capable of. 


### Extension of System Of Systems Synthesizer support

* List of prerequisites: Linux, Distributed systems
* Description of programming skills: C++
* Difficulty level: Medium-high
* List of potential mentors: Marco A. Gutierrez
* Detailed description: The System Of Systems Synthesizer (SOSS) allows the interconnection of different communication middlewares by specifying a configuration yaml file the nature of these connections. It currently supports options such as ros1, ros2, websockets, fiware and DDS. This task focuses on expanding the frameworks supported by SOSS. Support for other communication frameworks [ZeroMQ](https://zeromq.org) or [gRPC](https://grpc.io) will allow SOSS and all these frameworks to have access to a wider range of utilities and applications. The student will be expected to conduct research into the most important frameworks that can be added to SOSS along with the implementation that will come with it.

# Relevant resources
### Gazebo
[Gazebo web page](http://gazebosim.org/)

[Gazebo tutorials](http://gazebosim.org/wiki/Tutorials)

[Gazebo Q&A](http://answers.gazebosim.org/questions/)

[Gazebo mailing list](https://groups.google.com/a/osrfoundation.org/forum/#!forum/gazebo)

[Bitbucket (code and issue tracker)](https://bitbucket.org/osrf/gazebo)

### ROS
[ROS web page](http://www.ros.org/)

[ROS tutorials](http://www.ros.org/wiki/ROS/Tutorials)

[ROS Q&A](http://answers.ros.org/questions/)

[ROS mailing list](https://code.ros.org/mailman/listinfo/ros-users)

[List of code repositories](http://www.ros.org/wiki/Repositories)

### MoveIt!
[MoveIt! web page](http://moveit.ros.org/)

[MoveIt! tutorial](http://docs.ros.org/kinetic/api/moveit_tutorials/html/)

[MoveIt! support](http://moveit.ros.org/support/)

[Github (code and issues)](https://github.com/ros-planning/moveit)

### RMF
[RMF Core](https://github.com/osrf/rmf_core)

[RMF Presentation at ROSCon 2019](https://vimeo.com/378682748))

[SOSS Github code and issues](https://github.com/osrf/soss)

# Application template for students
If you meet the general requirements and are interested in working on one of the OSRF projects during the Google Summer of Code, you can apply by:

 * Sending an email to: gsoc@osrfoundation.org , with the subject line: GSoC Application, and
 * Submit your application through the [Google GSoC web site]([https://summerofcode.withgoogle.com) Your application should include the following information:

### Contact information
 * Your name
 * A phone number
 * An email address where we can reach you for daily communication

### Coursework
Please list relevant technical courses you have taken.  In particular, we are interested in your background in:

 * Robotics
 * Software engineering
 * Computer graphics
 * Physics simulation

### Experience
Please list any experience you’ve had in software development, including relevant class projects, internships, undergraduate or graduate research, and/or contributions to open source projects.  For each example, please include a brief description of the overall project along with the specific contributions you made and when you made them.

In addition to the above information, we are interested in concrete examples of your work, which may include:

 * Sample code: please send an example of code you have written that you are proud of; be prepared to answer questions about it.
 * Publications: if you have participated in undergraduate or graduate research, please include a copy of any relevant publications.
 * Specialized skills: if you have experience/skills in particular areas that you believe would be useful to one of our projects, please let us know.
 * Personal website: if you have a website that discusses your research or other projects, please include a link.
 * References: names and contact information for people you have worked with who can recommend you.

### Statement of intent
In a paragraph or two, describe your interests and background.  Please tell us which of the project ideas you are interested in and why you’d like to work on it.  If you have a proposal for a project not included on our list, please describe the idea clearly and provide a motivation for the work and a timeline for how you plan to accomplish it.