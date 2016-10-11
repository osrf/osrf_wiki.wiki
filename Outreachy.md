# Overview
The following list shows a set of ideas that can extend the functionality of some of the open source projects led by OSRF. The ideas are organized into four main projects: [Gazebo](http://gazebosim.org/), [ROS](http://ros.org), [CloudSim](https://bitbucket.org/osrf/cloudsim) and [Ignition Transport](https://bitbucket.org/ignitionrobotics/ign-transport).

Gazebo is a multi-robot simulator for outdoor environments. It is capable of simulating a population of robots, sensors and objects, but does so in a three-dimensional world. It generates both realistic sensor feedback and interactions between physically plausible objects.

ROS (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

CloudSim is a web application that launches in the cloud pre-configured machines designed to run many of the most common open source robotic tools, such as Gazebo and ROS.

The Ignition Transport C++ library combines ZeroMQ with Protobufs to create a fast and efficient message passing system. Asynchronous message publication and subscription is provided along with service calls and discovery.

All of the aforementioned projects require some degree of User Experience, Interaction, or Visual Design. Project complexity can range from creating a logo or image, to redesigning an entire interface or designing/styling a new feature from scratch.

The link between all projects is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

All the [Google Summer of Code projects](https://github.com/osrf/osrf_wiki/wiki/GSoC) are potentially available for Outreachy. Check out the list.

# Gazebo projects

## Add support for new robots in Gazebo
 * List of prerequisites: Linux, mercurial, experience with any CAD tool (Blender, SolidWorks, ...).
 * Description of programming skills: --
 * List of potential mentors: José Luis Rivero, Sergi Hernandez (IRI Robotics)
 * Detailed Description: There are multiple efforts in the Robotics community for supporting robots in Gazebo. However, some of these projects are incomplete or/and have not been integrated into the the main Gazebo codebase. The goal of this project is to integrate some of these robots in Gazebo or to create models for new robots. Examples: Nao, Bioloid Turtlebot2, Darwin-OP, Iris drone. This project could be combined with "Add support for new robots in ROS" to work on getting full Gazebo + ROS support for a commercial robot.

## Improve Tethered Camera Support in Gazebo
 * List of prerequisites: Linux, mercurial
 * Description of programming skills: C++
 * List of potential mentors: Ian Chen
 * Detailed Description: Gazebo supports a simple third person (tethered) camera that is able to follow the movement of a model. This is useful for tracking fasting moving models and maintaining a clear view of the model as it navigates in the simulation environment. There is however plenty of room for improvement. To improve the usability of this feature, some of the tasks are:
     * support changing the camera follow distance 
     * provide better orbiting functionality around the target model 
     * provide smoother camera motion for tracking fast moving models

## Improve support for lights in Gazebo
 * List of prerequisites: Linux, mercurial
 * Description of programming skills: C++
 * List of potential mentors: Louise Poubel
 * Detailed Description: Gazebo currently supports three light types: point, spot and directional. It's possible to insert new lights and change several of their parameters during simulation, such as colour. There's a lot of room for improving the support for lights though. 

    One of the [most](https://bitbucket.org/osrf/gazebo/issues/900/allow-attachment-of-lights-to-links) requested features in Gazebo is the ability to attach lights to robot models. That would make it possible to simulate things like self-driving cars with headlights and humanoid robots holding flashlights at night. A bonus would be to support attaching lights to robots through the [model editor](http://gazebosim.org/tutorials?tut=model_editor&cat=build_robot). 

    Other improvements such as inserting [custom lights](https://bitbucket.org/osrf/gazebo/issues/1942/insert-lights-from-the-left-panel) from the GUI, making them [selectable](https://bitbucket.org/osrf/gazebo/issues/1438/make-it-possible-to-select-lights-in-the) in the scene or adding new light types would be in scope as well.

    <img src="https://github.com/chapulina/gzgif/blob/master/robot_party.gif" width="200">

## The big gazebo documentation index

 * List of prerequisites: mercurial, basic robotics concepts 
 * Description of programming skills: HTML/CSS, web frameworks
 * List of potential mentors: José Luis Rivero
 * Detailed Description: the gazebo project has a [good documentation section](http://gazebosim.org/tutorials) which includes dedicated tutorials to cover specific user actions and Guided tutorials for beginner or intermediate users. Gazebo also has a [QA site](http://answers.gazebosim.org) which is used by the community to document specific issues or ask for help. When users look for specific topics in search engines links can lead to gazebo tutorials, gazebo tutorials specific section, gazebo answers, ros answers, github sites, doxygen documentations, external blogs, etc. 

   The idea of the project is to create a big documentation index that can be use as main reference to look for all gazebo specific topics and find quick links to different places where the relevant information is hosted. This does not try to replace our categorize or guided tutorials indexes but give another way to quickly access to documentation, specially generating pages that can be search using browser quicksearch mechanism. The community should have an easy way to edit or propose changes or new links to the site leading to a collaborative maintenance.

   There is a [minimal web stub](http://packages.osrfoundation.org/gz_big_index/) implementing part of the idea.


## Dynamic support for optional features/libraries

 * List of prerequisites: c++, cmake, compilers
 * Description of programming skills: --
 * List of potential mentors: José Luis Rivero
 * Detailed Description: gazebo currently has support for many optional features like: different physics engines, several audio libraries or the Oculus Rift among many others. The optional support is enabled at configuration time (when running cmake when compiling from source) if the corresponding libraries are found in the system.

   When generating packages the OSRF tries to support as many optional features as possible. This brings the side effect of having gazebo packages that depends on many others directly (and a huge list if we include the second level of dependencies). Probably many users are not interested into having all the possible extra features, but they need to install all packages to have gazebo using packages.

   The idea of this project is try to convert these optional features into code that can be [dynamically loaded](https://en.wikipedia.org/wiki/Dynamic_loading). This way when gazebo starts it can try to detect which libraries are present in the system and load the corresponding code from there so users won't need to mandatory install software in the system that they are not interested on.

# ROS projects

## TurtleBot User Experience improvements
 * List of prerequisites: Linux, git
 * Description of programming skills: python, c++
 * Difficulty level: Medium
 * List of potential mentors: Tully Foote
 * Detailed description: The TurtleBot is a important platform for users to learn about robotics.
The primary goal of this internship will be to improve the user experience TurtleBot users, through improved demos, sample applications, and tutorials.
 * Communication: [TurtleBot Discourse Category](http://discourse.ros.org/c/turtlebot), [Q&A webpage](http://answers.ros.org).


## Add support for new robots in ROS
 * List of prerequisites: Linux, git, mercurial
 * Description of programming skills: C++, cmake, python
 * List of potential mentors: José Luis Rivero, Sergi Hernandez (IRI Robotics)
 * Detailed Description: There are multiple efforts in the Robotics community for supporting robots out of the box in ROS. However, some of these projects are incomplete or/and have not been released as ROS official packages. The goal of this project is bring new support for real robots to ROS that can work out-of-the-box from ROS official repositories.

# CloudSim and GZWeb projects

 * List of prerequisites: Linux, git, mercurial.
 * Description of programming skills: javascript, webgl, HTML, CSS, Polymer, bower, npm, node, Redis

## Improve Gzweb
 
 * Upgrade to the latest version of socket.io, three.js, jquery mobile
 * Find and minimize the memory leaks.
 * Rewrite gzweb in a single server that handles both the webgl connection and http, uses the installed models and allows Cloudsim users to log in.
 * Add support for STL and OBJ models in Gzweb  
 * List of potential mentors: Louise "Chapulina" Poubel and Hugo "Hugomatic" Boyer

## Cloudsim playground

 * Build a simulation service that is triggered by code check-in and runs automatically
 * Make a leaderboard to rank simulation runs
 * Integrate gzweb with Cloudsim 
 * List of potential mentors: Louise "Chapulina" Poubel and Hugo "Hugomatic" Boyer

# Ignition Transport projects

## Create a C wrapper
 * List of prerequisites: Linux, mercurial.
 * Description of programming skills: C++, C, templates.
 * List of potential mentors: Carlos Agüero
 * Detailed Description: Create a C wrapper for the C++ _Node_ class. This will help with integration on embedded systems and will potentially allow the creation of future wrappers on other programming languages.

## Add support for message throttling
 * List of prerequisites: Linux, mercurial.
 * Description of programming skills: C++ (bonus points if you're familiar with templates).
 * List of potential mentors: Carlos Agüero
 * Detailed Description: Implement message throttling to be able to control the number of messages delivered to the user. This could be an option that both publishers and subscribers can use. 

## Add support for _WaitForXXX_ family of functions
 * List of prerequisites: Linux, mercurial.
 * Description of programming skills: C++ (bonus points if you're familiar with condition variables).
 * List of potential mentors: Carlos Agüero
 * Detailed Description: Nadya Ampilogova (GSoC 2016) worked on _[WaitForSubscriber(<topic>)](https://bitbucket.org/ignitionrobotics/ign-transport/pull-requests/158/issue_47-wait-for-subscribers/diff)_ and this project will tackle the implementation of the following related functions:

  * WaitForPublisher(<topic>)
  * WaitForService(<service>)
  * WaitForSrvProviders(<service>)

These functions will help synchronizing the nodes involved during the communication and will
help a lot of tests too. For example, imagine a situation where you want to request
a service but you want to be blocked until the service provider is ready.

# Relevant resources
## Gazebo
[Gazebo web page](http://gazebosim.org/)

[Gazebo tutorials](http://gazebosim.org/wiki/Tutorials)

[Gazebo Q&A](http://answers.gazebosim.org/questions/)

[Gazebo mailing list](https://groups.google.com/a/osrfoundation.org/forum/#!forum/gazebo)

[Bitbucket (code and issue tracker)](https://bitbucket.org/osrf/gazebo)

## ROS
[ROS web page](http://www.ros.org/)

[ROS tutorials](http://www.ros.org/wiki/ROS/Tutorials)

[ROS Q&A](http://answers.ros.org/questions/)

[ROS mailing list](https://code.ros.org/mailman/listinfo/ros-users)

[List of code repositories](http://www.ros.org/wiki/Repositories)

## CloudSim
[CloudSim web page](http://gazebosim.org/wiki/CloudSim)

[CloudSim tutorials](http://gazebosim.org/wiki/CloudSim/Tutorials)

[Bitbucket (code and issue tracker)](https://bitbucket.org/osrf/cloudsim)

## Ignition Transport
[Main web page](http://ignitionrobotics.org/)

[Tutorials](http://ignition-transport.readthedocs.io/en/default/)

[Bitbucket (code and issue tracker)](https://bitbucket.org/ignitionrobotics/ign-transport)

# Application template for participants
If you meet the general requirements and are interested in working on one of the OSRF projects during the Outreach Program, you can apply by:

 * Sending an email to: [outreachy@osrfoundation.org](mailto:outreachy@osrfoundation.org) , with the subject line: Outreachy application, and
 * Fill out the [Outreachy application](https://wiki.gnome.org/OutreachProgramForWomen#Send_in_an_Application) and follow its instructions. All applications must be received by October 17, 2016. Besides the common information for all Outreachy applicants, your application should include the following information:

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
In a paragraph or two, describe your interests and background. Please tell us which of the project ideas you are interested in and why you’d like to work on it.  If you have a proposal for a project not included on our list, please describe the idea clearly and provide a motivation for the work and a timeline for how you plan to accomplish it.