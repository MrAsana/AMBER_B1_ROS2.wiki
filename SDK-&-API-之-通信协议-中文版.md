- [单位及名词:](#单位及名词)
- [**一、机器人初始化**](#一机器人初始化)
  - [**1.机械臂电源开关操作**](#1机械臂电源开关操作)
  - [**2.机械臂 Listening 模式**](#2机械臂-listening-模式)
  - [**3. 零位标定**](#3-零位标定)
- [**二、关节控制**](#二关节控制)
  - [**1.获取某关节当前状态**](#1获取某关节当前状态)
  - [**2. 单个关节控制**](#2-单个关节控制)
  - [**3. 多个关节一次控制**](#3-多个关节一次控制)
  - [**4. 笛卡尔空间**](#4-笛卡尔空间)
- [**三、示教模式**](#三示教模式)
  - [**1. 进入录制/示教模式**](#1-进入录制示教模式)
  - [**2. 退出示教模式**](#2-退出示教模式)
  - [**3. 回放模式**](#3-回放模式)
  - [**4. 回放停止（退出回放模式）**](#4-回放停止退出回放模式)
- [**四、末端工具**](#四末端工具)
  - [**1. 夹爪控制**](#1-夹爪控制)


## 单位及名词:
> **速度**: 弧度/秒;

> **位置**: 弧度;

> **时间**: 秒;

> **电流**: A;

> **电压**: V;

> **关节 ID**: 取值 1~9. 1-7为关节ID, 8 夹爪 V1版, 9为夹爪 V2版.

## **一、机器人初始化**
 ### **1.机械臂电源开关操作**

  **请求指令格式：**
> - 请求长度为 10 字节，数据均为小端。
> - 0~1 字节为指令编号（uint16\_t） 为 10。
> - 2~3 字节为为该指令长度（uint16\_t），为 10。
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中。
> - 8~9 字节(uint16\_t）,0 是下电，1 是上电。


<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 10</td><td colspan="2">Length, 10</td><td colspan="4">Joint ID</td><td colspan="2">0: POWER OFF，1: ON</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="2">uint16_t</td>
  </tr>
</table>

> - 4~7 bytes is set to 0 by default, that means to power on all joints. 

 **返回指令格式：**
> - 返回长度为 9 字节
> - 第 9 字节为指令的执行状态
> - 0：表示失败 ， 1：表示成功

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 10</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID</td><td colspan="1">0: Failure，1: Success</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

> - Joint ID, rang 0~9. 0-7 means robotic arm joint, 8 means Gripper V1, 9 means Gripper V2.


 ### **2.机械臂 Listening 模式**

各关节正常待机，处于接收控制指令状态 

 **请求指令格式：**
> - 请求长度为 8 字节，数据均为小端。
> - 0~1 字节为指令编号（uint16\_t） 为 11。
> - 2~3 字节为为该指令长度（uint16\_t），为 8。
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中。


<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 11</td><td colspan="2">Length, 8</td><td colspan="4">Joint ID</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

 **返回指令格式：**
> - 返回长度为 15 字节
> - 前 8 个字节：（编号为请求中的关节ID）


<table>
  <tr>
   <td>First 8 Btyes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 11</td><td colspan="2">Length, 15</td><td colspan="4">Joint ID return</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

> - The last 7 Bytes：|1~7 means Joint status| ，if anyone is 0, that means the robot is not ready yet.
> - Joint ID returned is 1~9，type is uint8.
> - **Joint ID of 8, represent I\/O Tools, Gripper V1, 9 means Gripper V2


<table>
  <tr>
   <td>Last 7 Btyes</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="7">Joint 1~7 status</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="7">uint8_t</td>
  </tr>
</table>

 ### **3. 零位标定**

 **请求指令格式：**

> - 请求长度为 12 字节，数据均为小端。
> - 0~1 字节为指令编号（uint16\_t） 为 7。
> - 2~3 字节为为该指令长度(=（uint16\_t），为 8。
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中。
> - 8~11 字节（uint32\_t）为需要标定零位关节的编号（1\~8）。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 7</td><td colspan="2">Length, 12</td><td colspan="4">Joint ID</td><td colspan="4">Joint ID to be calibrated<br>1~9</td>
 </tr> 
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>


 **返回指令格式：**
> - 返回长度为 9 字节。
> - 第 9 字节为指令的执行状态。
> - 0：表示失败、1：表示成功。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 7</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID</td><td>0: Failure，1: Success</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

## **二、关节控制**
 ### **1.获取某关节当前状态**

 **请求指令格式：**

> - 指令长度为 8 字节，数据均为小端。
> - 0~1 字节为指令编号（uint16\_t） 为 1。
> - 2~3 字节为为该指令长度（uint16\_t），为 8。
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 1</td><td colspan="2">Length, 8</td><td colspan="4">Joint ID</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

**返回指令格式：**
> - 返回长度为 120 字节。
> - 前 8 个字节：关节 ID 即为请求的具体某个关节的编号（取值范围 0~7，其中 7 为末端夹爪 ID）。


<table>
  <tr>
   <td>First 8 bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 1</td><td colspan="2">Length, 120</td><td colspan="4">Joint ID</td>
 </tr>
  <tr>
   <td>Type</td><td colspan="8">uint8_t</td>
  </tr>
</table>

> - 后 112 字节顺序为：|1\~8 关节位置|1\~8 关节速度|xyz 三个位置|rpy 三个姿态| 三个线速度|三个角速度|臂角|
> - 数据皆为 float。

<table>
  <tr>
   <td>Last 112 bytes</td><td>Joint 1~7 position</td><td>Joint 1~7 speed</td><td>X-Y-Z position</td><td>R-P-Y</td><td>X-Y-Z speed</td><td>Anglular speed</td><td>Arm Angle</td>
  </tr>
  <tr>
   <td>Type</td><td colspan="7">float</td>
  </tr>
</table>

### **2. 单个关节控制**

> - ### **请求指令格式：**
> - 请求长度为 44 字节，数据均为小端。
> - 前 8 个字节为，命令编号、长度值、编号（关节 ID）。
> - 后 36 字节为： |1~8 关节的位置|运行到该位置的时间|

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8~43</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 4</td><td colspan="2">Length, 44</td><td colspan="4">Joint ID</td><td>Joint target position | Time to target</td>
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

 **返回指令格式：**

> - 返回长度为 9 字节。
> - 第 9 字节为指令的执行状态 0：表示失败 1：表示成功。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 4</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID</td><td colspan="1">0: Failure，1: Success</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

### **3. 多个关节一次控制**

**请求指令格式：**

> - 请求长度共 12+36\*N 字节（总长度需小于500K）。
> - 前 12 个字节为：

<table>
  <tr>
   <td>First 12 bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 5</td><td colspan="2">Length, 12+36\*N</td><td colspan="4">Joint ID</td><td colspan="4">N Data List</td>
 </tr> 
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>

> - 后面每 36 字节为：|1~8 关节的位置|运行到该位置的时间|
> - 其中时间为累加的。
> - 第 2 帧的时间要表示从开始到第二帧位置的时间。

<table>
  <tr>
   <td>Every 36 bytes of N</td><td> 12~35 </td> 
  </tr>
  <tr>
   <td>Data</td><td>Joint ID 1~7 position | Time to target</td>
 </tr> 
  <tr>
   <td>Type</td><td>uint32_t</td>
  </tr>
</table>


 **返回指令格式：**

> - 返回长度为 9 字节。
> - 第 9 字节为指令的执行状态 0：表示失败 1：表示成功。


<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 5</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID</td><td>0: Failure，1: Success</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

### **4. 笛卡尔空间**

 **请求指令格式：**
> - 请求长度为 36 字节，数据均为小端。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8~35</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 6</td><td colspan="2">Length, 36</td><td colspan="4">Joint ID</td><td>|X-Y-Z|R-P-Y|Time to target|</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td>uint32_t</td>
  </tr>
</table>

 **返回指令格式：**

> > - 返回长度为 9 个字节。
> > - 第 9 字节为指令的执行状态。
> > - 0：表示失败、1：表示成功、2：ik 错误。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 6</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID</td><td>0: Failure，1: Success, 2: ik error</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

## **三、示教模式**
### **1. 进入录制/示教模式**

**请求指令格式：**

> - 请求长度为 8 字节，数据均为小端。
> - 0~1 字节为指令编号（uint16\_t） 为 2。
> - 2~3 字节为为该指令长度（uint16\_t），为 8。
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中。


<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 2</td><td colspan="2">Length, 8</td><td colspan="4">Joint ID</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>


 **返回指令格式：**
> - 返回长度为 9 字节。
> - 第 9 字节为指令的执行状态。
> - 0：表示失败、1：表示成功、2：当前已处于示教模式。


<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 2</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID returned</td><td>result<br>0/1/2</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

### **2. 退出示教模式**

 **请求指令格式：**

> - 请求长度为 8 字节，数据均为小端。
> - 0~1 字节为指令编号（uint16\_t） 为 3。
> - 2~3 字节为为该指令长度（uint16\_t），为 8。
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中。


<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 3</td><td colspan="2">Length, 8</td><td colspan="4">Joint ID</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>


**返回指令格式：**
> - 返回长度为 9 字节。
> - 第 9 字节为指令的执行状态。
> - 0：表示失败、1：表示成功、2：当前已处于示教模式。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 3</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID returned</td><td>Result<br>0/1</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

### **3. 回放模式**

**Refer to: [**3. 多个关节一次控制**](#3-多个关节一次控制)

### **4. 回放停止（退出回放模式）**

**请求指令格式：**

> - 请求长度为 8 字节，数据均为小端。
> - 0~1 字节为指令编号（uint16\_t） 为 8。
> - 2~3 字节为为该指令长度（uint16\_t），为 8。
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中。

<table>
  <tr>
   <td>Request bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 8</td><td colspan="2">Length, 8</td><td colspan="4">Joint ID</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td>
  </tr>
</table>


 **返回指令格式：**
> - 返回长度为 9 字节
> - 第 9 字节为指令的执行状态
> - 0：表示失败、1：表示成功。

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 8</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID returned</td><td>Result<br>0/1</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

## **四、末端工具**
### **1. 夹爪控制**

 **请求指令格式：**
> - 请求长度为 12 字节，数据均为小端
> - 0~1 字节为指令编号（uint16\_t）：为9 
> - 2~3 字节为为该指令长度（uint16\_t），为 8
> - 4~7 字节为编号(uint32\_t)，会附加在返回的数据中
> - 8~9 字节（uint16\_t）,0 是松开，1 是夹紧
> - 10\~11 字节（uint16\_t）,力度取值范围 1\~300；默认是 10
> - The 12th byte represents Gripper ID, value=0 means 0x18 (Gripper V1) ; Value=1 means 0x19(Gripper V2)

<table>
  <tr>
   <td>First 12 bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 9</td><td colspan="2">Length, 12</td><td colspan="4">Joint ID</td><td colspan="2">Action<br>0: Release|1: Hold></td><td colspan="2">Intensity</td>
 </tr> 
  <tr>
   <td>Type</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td><td colspan="4">uint32_t</td><td colspan="2">uint16_t</td><td colspan="2">uint16_t</td>
  </tr>
</table>


 **返回指令格式：**
> - 返回长度为 9 字节
> - 第 9 字节为指令的执行状态
> - 0：表示失败、1：表示成功

<table>
  <tr>
   <td>Return bytes</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td>
  </tr>
  <tr>
   <td>Data</td><td colspan="2">Command Number, 9</td><td colspan="2">Length, 9</td><td colspan="4">Joint ID</td><td>Result: 0/1</td> 
 </tr>
  <tr>
   <td>Type</td><td colspan="9">uint8_t</td>
  </tr>
</table>

