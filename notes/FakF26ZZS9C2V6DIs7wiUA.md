# ROS 2 Communication
- Topics: For continuous data streams.
- Services: For synchronous request/response interactions (short tasks which happen immediately).
- Actions: For long-running tasks with feedback (tasks that may take some time to complete).

For consistent communication, each interface uses definitions provided in .msg, .srv, or .action files.
## 1. Topic communication
ROS 2 breaks complex systems down into many modular nodes. Topics are a vital element of the ROS graph that act as a bus for nodes to exchange messages.

![](https://g0v.hackmd.io/_uploads/HJ2ue2yemg.png)

- Asynchronous, one-way communication
- Multiple publishers and subscribers can share the same topic


## 2. Service communication
Services are another method of communication for nodes in the ROS graph. Services are based on a call-and-response model versus the publisher-subscriber model of topics. While topics allow nodes to subscribe to data streams and get continual updates, services only provide data when they are specifically called by a client.
![](https://g0v.hackmd.io/_uploads/ryIeX2Jl7x.png)

- Synchronous communication
- Ideal for short-lived operations that require confirmation, or provide a result in response to a request

## 3. Parameter
A parameter is a configuration value of a node. You can think of parameters as node settings. A node can store parameters as integers, floats, booleans, strings, and lists. In ROS 2, each node maintains its own parameters.

## 4. Action communication
Actions are one of the communication types in ROS 2 and are intended for long running tasks. They consist of three parts: a goal, feedback, and a result.
![](https://g0v.hackmd.io/_uploads/rJxF6Enkg7e.png)

- Asynchronous, with feedback and result
- Suitable for operations that take time

### Key differences between ROS interfaces

![](https://g0v.hackmd.io/_uploads/BygBtFnkg7l.png)

# ROS2 QoS policies
![](https://g0v.hackmd.io/_uploads/SJ8AmTyxXl.png)

Qoc liveliness demo
![](https://g0v.hackmd.io/_uploads/r1lF4pkx7l.png)

# ROS 2 command
![](https://g0v.hackmd.io/_uploads/Hy28UakeQl.png)

![](https://g0v.hackmd.io/_uploads/Hyet_Uayl7x.png)















