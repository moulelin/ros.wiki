<img src="pics/LOGOS.png">

[[_TOC_]]

This page contains a 'CheatSheet' about the usage of the most common (but not all) command during the usage of ROS Kinetic.
The usage however can alter in different distributions of ROS.

**HINT**: Pressing <**TAB**> while writing a command will automatically supplement the missing part of the command (if it is unambiguous).

## Ubuntu commands
| **Command**            | **Function**                                                    |
|------------------------|-----------------------------------------------------------------|
| `cd <folder>`, `cd ..` | changing directory.                                             |
| `chmod +x`             | Enabling file function (+x = add execution permission).         |
| `cp`                   | Copy.                                                           |
| `dir`                  | List the content of a directory.                                |
| `echo`                 | Display a line of text.                                         |
| `grep`                 | Search.                                                         |
| `help`                 | Listing the usable commands.                                    |
| `ls`                   | ist directory contents (color coded).                           |
| `mkdir <folder>`       | Making a directory.                                             |
| `nano <file>`          | Opening (editing) a file with nano.                             |
| `rkdir <folder>`       | Remove directory.                                               |
| `rm <file>`            | Remove file.                                                    |
| `sudo`                 | Execute with Admin permission.                                  |
| `touch <file>`         | Making an empty file. Modify the timestamp of an existing file. |
| `vim <file>`           | Opening (editing) a file with vim.                              |

## ROS commands

### File system
| **Command**                             | **Function**                                                                                           |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Common**                              |                                                                                                        |
| `roscd <pkg>`                           | Change directory to the package.                                                                       |
| `roscp <pkg> <file> <destination>`      | ROS specific copy.                                                                                     |
| `rosed <file>`                          | File modification.                                                                                     |
| `roswtf <pkg>`                          | Displays errors and warnings about a running ROS system or launch file                                 |
| `catkin_create_pkg <pkg> <dep1> <dep2>` | New package creation (name, list of dependencies)                                                      |
| `catkin_make`                           | Build the ROS workspace with catkin                                                                    | 
| **Startup**                             |                                                                                                        |
| `roscore`                               | Starting ROS system (must be running).                                                                 |
| `rosrun <pkg> <node>`                   | Run a ROS node.                                                                                        |
| `roslaunch <pkg> <file.launch>`         | Starts a roscore (if needed), local nodes, remote nodes via SSH, and sets parameter server parameters. |

### Control units
| **Command**                        | **Function**                                                                      |
|------------------------------------|-----------------------------------------------------------------------------------|
| **rosnode**                        | **Debugging information about ROS nodes**                                         |
| `rosnode ping`                     | Node connectivity test.                                                           |
| `rosnode list`                     | List active nodes.                                                                |
| `rosnode info`                     | Print node information.                                                           |
| `rosnode machine`                  | List all nodes running on a machine.                                              |  
| `rosnode kill` / Ctrl+C            | Kills a running node.                                                             |
| **rostopic**                       | **Commands concerning Topics**                                                    |
| `rostopic bw`                      | Display bandwidth used by a topic.                                                |
| `rostopic echo` `rostopic echo -c` | Print messages to the screen (with `-c` clear the the screen after each message). | 
| `rostopic find`                    | Find topics by type.                                                              |
| `rostopic hz`                      | Display publishing frequency.                                                     |
| `rostopic info`                    | Display information about an active topic.                                        |
| `rostopic list`                    | Listing all published topics.                                                     |
| `rostopic pub`                     | Publish data on topic.                                                            |
| `rostopic type`                    | Display the type of a topic.                                                      |
| **rosservice**                     | **Commands concerning Services**                                                  |
| `rosservice list`                  | Display information about active services.                                        |
| `rosservice node`                  | Display the name of the node providing the service.                               |
| `rosservice call`                  | Call a service with the given arguments.                                          |
| `rosservice args`                  | List the arguments of a service.                                                  |
| `rosservice type`                  | Display the type of a service.                                                    |
| `rosservice uri`                   | Display the service ROSPC uri.                                                    |
| `rosservice find`                  | Find services by service type.                                                    |
| **rosparam**                       | **Commands setting the ROS parameters**                                           |
| `rosparam set`                     | Setting a ROS parameter.                                                          |
| `rosparam get`                     | Getting a ROS parameter.                                                          |
| `rosparam load`                    | Loading ROS parameters from a file.                                               |
| `rosparam dump`                    | Dumping ROS parameters to a file.                                                 |
| `rosparam delete`                  | Delete ROS parameter.                                                             |
| `rosparam list`                    | List ROS parameter names.                                                         |
| **rosmsg/rossrv**                  | **Displays Message/Service (msg/srv) data structure definitions.**                |
| `rosmsg show`                      | Display the fields in the msg/srv.                                                |
| `rosmsg list`                      | Display names of all msg/srv.                                                     |
| `rosmsg md5`                       | Display the msg/srv md5 sum.                                                      |
| `rosmsg package`                   | List all the msg/srv in a package.                                                |
| `rosmsg packages`                  | List all packages containing the msg/srv.                                         |

### Logging
| **Command**                | **Function**                                 |
|----------------------------|----------------------------------------------|
| **rosbag**                 |                                              |
| `rosbag record <topic>`    | Recording a Bag file with a specified topic. |
| `rosbag play <.bag>`       | Play the content of a bag file.              |
| `rosbag compress <.bag>`   | Compress one or more bag files.              |
| `rosbag decompress <.bag>` | Decompress one or more bag files.            |
| `rosbag filter`            | Filter the content of a bag file.            |

### Observation
| **Command** | **Function**                                         |
|-------------|------------------------------------------------------|
| **rqt**     |                                                      |
| `rqt_graph` | RQT graph: displaying the graph of running ROS nodes |


Source: [ROS Kinetic Cheatsheet](https://w3.cs.jmu.edu/spragunr/CS354_S19/handouts/ROSCheatsheet.pdf)