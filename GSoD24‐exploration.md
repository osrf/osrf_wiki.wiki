# Overview
This document describes a list of potential ideas created for the [2024 Google Season of Docs](https://developers.google.com/season-of-docs). However, the ideas are open to everyone with interest on collaborating, and Open Robotics is open to new ideas. If you would like to suggest new projects please email gsod AT openrobotics.org.

# Gazebo Robotics project ideas list

1. *Create a Gazebo Book* -- Consolidate all the existing documentation, tutorials and examples into a cohesive and structured single document that can be read from beginning to end. 


# ROS project ideas list

1. *Migrate ROS 2 Design Docs* -- The Robot Operating System (ROS) is currently in the process of transitioning from its first major version, ROS 1, to its second major version ROS 2. This transition process started in earnest in 2017 and should be completed by 2025. As part of the early development of ROS 2 we created a series of [community design documents](http://design.ros2.org/). These design documents were used to drive community discussion and educate the broader ROS community about the ROS 2 effort. As ROS 2 has matured the bulk of our documentation efforts have moved to developing the [ROS 2 documentation](https://docs.ros.org/en/rolling/). As such, the ROS 2 design documents have languished and become partially out dated. The design documents have also become a point of confusion for the broader ROS community, and current ROS 2 implementations may differ from the original design documents. However, many of these design documents still contain information that remains relevant to the ROS community. The ROS team has made the decision to update these documents and move them into existing ROS documentation. We are seeking a GSoD student to assist us with transitioning content from these design documents into the more widely used ROS 2 documentation.
1. *Translations* -- Translation of (docs.ros.org)[https://docs.ros.org] - there have been several people asking how to create translated versions of the documentation.  We need to figure out how translation would work with our documentation build tool (Sphinx), and come up with a process for contributors and reviewers of the translated pages (since the core team likely won't be able to read/review them).
1. *CLI Examples* -- Examples are a critical part of learning how to use new tools, and most high-quality API documentation includes example code along with documentation of of parameters, invariants, and return values. As it stands, most of ROS's CLI tools do not list examples of the CLI used in the wild. A fantastic project would be to (1) add examples to the built-in help file for the ROS 2 CLI and then add similar documentation to docs.ros.org. 
1. *Awesome ROS Community Contributions* -- Our developer advocate has five years worth of community contributed blogs, forum posts, Github repositories, and videos. For this project the student will vet these community contributions, organize them by topic areas, and create an index of community contributed resources on docs.ros.org. The student will be responsible for creating the information architecture for these contributions and providing short descriptions that contextualize the contributions.  

# Infrastructure project ideas list

# Shared Projects

1. *Improved ROS / Gazebo Integration Guide.* -- Modern Gazebo now ships with ROS as a pre-built binary, but users still have difficulty switching between simulated and real robots. Working with one of our core developers, the student will write a series of tutorials that explain all of the different simulation assets, how to create them, and how to set up your robot to use Gazebo for simulation. This project will touch on both ROS and Gazebo, and work through common integration examples.
