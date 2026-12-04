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

![](https://g0v.hackmd.io/_uploads/SJMcYTkemx.png)

![](https://g0v.hackmd.io/_uploads/Hy2kqp1gQg.png)

# ROS 2 security

SROS包含下面三種 DDS 功能:
- encryption (加密)
- authentication (認證)
- access control (存取控制)

SROS 繼承 DDS Security 三種設定檔案:
- identity: 認證身份的工具，public/private key
- permission: 權限設定，可以存取哪些 topic
- governance： 設定 global 的安全策略，所有 node 都必須要遵守

SROS 有兩個概念來包含這些檔案:
- keystore: 存放 global 的設定和 CA 的 public & private key
- enclave: 「安全飛地」的概念，一個 keystore 內可以有多個 enclave，有獨立的 config 和 key，確保不會受到彼此影響

# DDS (data distribution service)
- 以資料為導向 (發佈的資料會指定topic, 有興趣的人可以自行訂閱,不需要管這資料是誰傳來的)
- 去中心化架構(任何人都可以隨意加入或離開通訊網路, 不會有通訊上的問題)
- 豐富的 QoS (reliability, durability, transport priority)

![](https://g0v.hackmd.io/_uploads/HJ8gbkexXg.png)

# Navigation2 流程
1. 地圖提供:提供預建好的地圖或使用SLAM建圖。
2. 初始定位:根據地圖獲取機器人初始姿態。
3. 全局規劃:根據目標計算全局路徑。
4. 局部規劃:根據全局路徑和障礙計算局部路徑。
5. 控制器:生成速度指令控制機器人運動。
6. 自主避障:感知障礙並局部重新規劃路徑。
7. 姿態估計:結合里程計、IMU等資料進行定位。
8. 適應地圖:使用動態地圖管理環境變化。
9. 行為控制:協調各組件,實現高層任務控制。

![](https://g0v.hackmd.io/_uploads/ryge4VJle7g.png)


















