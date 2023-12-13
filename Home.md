Welcome to the AX_SDK Doc.

# 简介

欢迎开启机器人开发之旅，基于景行慧动机器人 SDK 可以快速实现对机器人的全面控制，打造属于自己的机器人。当前文档主要介绍如何使用 JavaScript 语言开发一个机器人应用。

## SDK 组织结构

### 机器人地图与位置

与机器人本身地图数据和位置的相关操作，如切换地图、定位等。

### 机器人运动控制

提供机器人运动控制、状态获取及相关参数设置的接口。

### 硬件控制

机器人关联硬件设备的控制接口，如喷雾器（消杀类机器人）、箱门（送物机器人）及灯带控制。

### 任务操作

提供对于机器人任务相关的控制接口。

### 地图操作

提供基于 Web 的地图显示、编辑等接口。

## 预备知识

所有 SDK 工具包都由 Node.js 模块形式提供，需要开发者对 Node.js 及 JavaScript 有一定了解，如果未接触过 Node.js 及 JavaScript，请先浏览下 Node.js 及 JavaScript 官方文档：

* [Node.js 官方文档](https://nodejs.org/zh-cn/docs/)
* [JavaScript 文档](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
---
# 入门指南

## 开发环境配置

机器人应用的开发需要依赖 Node.js 环境及 IDE 工具。

### Node.js 环境安装

机器人应用的编译及调试工具是基于 Node.js 开发的，必须配置 Node.js 运行环境才能正常使用。

根据实际情况下载并安装 Node.js 运行环境：https://nodejs.org/en/download/

### IDE 工具

机器人应用的开发使用 JavaScript 语言，推荐使用 WebStorm 或 Visual Studio Code 来进行开发

- [WebStorm](https://www.jetbrains.com/zh-cn/webstorm/)
- [Visual Studio Code](https://code.visualstudio.com/)

### 将 SDK 引入项目

```
# npm i -save-dev @autoxing/robot-js-sdk
```

## SDK 初始化示例

SDK 初始化完成后才可以正常使用。以下为 SDK 初始化代码示例：

```typescript
import { AXRobot, AppMode } from "@autoxing/robot-js-sdk";

// 创建 AXRobot 实例
const axRobot = new AXRobot("<appId>", "<appSecret>", AppMode.WAN_APP);

// 初始化 AXRobot 实例
const successed = await axRobot.init();
if (successed) {
  try {
    // 连接指定机器人
    const res = await axRobot.connectRobot({
      robotId: "<robotId>"
    });
    console.log("connect success: " + res.robotId);
    // do something with robot
  } catch(err) {
    console.log(err.errText)
  }
} else {
  // 初始化失败
}
```

> * **appId** - 应用 ID，可向相关运营人员申请提供
> * **appSecret** - 数据请求密钥，可向相关运营人员申请提供

[示例](https://service.autoxing.com/sdk/v1.0/example/#/)

## SDK 私有化示例

SDK 初始化完成后才可以正常使用。以下为 SDK 私有化代码示例：

```typescript=1
import { AXRobot, AppMode } from "@autoxing/robot-js-sdk";

// 创建 AXRobot 私有化实例
const axRobot = new AXRobot("<appId>", "<appSecret>", AppMode.WAN_APP, "<serverUrl>", "<websocketUrl>");

// 初始化 AXRobot 实例
const successed = await axRobot.init();
if (successed) {
  try {
    // 连接指定机器人
    const res = await axRobot.connectRobot({
      robotId: "<robotId>"
    });
    console.log("connect success: " + res.robotId);
    // do something with robot
  } catch(err) {
    console.log(err.errText)
  }
} else {
  // 初始化失败
}
```

> * **appId** - 应用 ID，可向相关运营人员申请提供
> * **appSecret** - 数据请求密钥，可向相关运营人员申请提供
> * **serverUrl** - 私有化服务地址
> * **websocketUrl** - 私有化websocket地址 - 可选

> * **说明:** 
> * **1:** 需要使用sdk版本v1.0.74或以上
> * **2:** 若只填写serverUrl，不填写websocketUrl，则websocketUrl会根据serverUrl自动生成websocket连接地址
> * **例如:** <http://127.0.0.1:8080/> -> <ws://127.0.0.1:8080/>、<https://127.0.0.1:8080/> -> <wss://127.0.0.1:8080/>
> * **3:** 若是填写websocketUrl，则使用当前填写url

[示例](https://service.autoxing.com/sdk/v1.0/example/#/)

## 地图显示示例

在 HTML 文件中定义地图容器：

```html
...
<div id="map" style="width:100%;height:500px;"></div>
...
```

初始化地图

```typescript
import { AXRobot, AppMode } from "@autoxing/robot-js-sdk";

// 创建 AXRobot 实例
const axRobot = new AXRobot("<appId>", "<appSecret>", AppMode.WAN_APP);
const success = await axRobot.init();

if (success) {
// 创建地图
const axMap = axRobot.createMap("map"); // map 为 HTML 容器标签的 id

// 设置地图显示的区域
axMap.setAreaMap("<areaId>");  // areaId 为地图区域标识

// do something with map
```

[示例](https://service.autoxing.com/sdk/v1.0/example/#/)

# SDK 参考

## SDK 初始化

### 初始化

#### `init() -> {Promise.<boolean>}`

初始化实例

##### 返回值 `Promise.<boolean>`

初始化是否成功

* `true` - 成功
* `fales` - 失败

##### 示例

```typescript
import { AXRobot, AppMode } from "@autoxing/robot-js-sdk";

const axRobot = new AXRobot("<appId>", "<appSecret>", AppMode.WAN_APP);
const successed = await axRobot.init();
if (successed) {
  // 初始化成功
  ...
} else {
  // 初始化失败
  ...
}
```

### 释放

#### `destroy() -> {void}`

销毁机器人操作实例

##### 参数

无

##### 返回值

无

##### 示例

```typescript=1
...
axRobot.destroy();
...
```
---
## 连接机器人

### 连接

#### `connectRobot(req) -> {Promise}`

连接机器人

##### 参数

| 名称  | 数据类型   | 说明     |
| ----- | ---------- | -------- |
| `req` | ReqConnect | 连接参数 |

##### 返回值 `Promise`

无

##### 示例

```typescript=1
// 初始化机器人操作实例
...
try {
  const res = await axRobot.connectRobot({
    robotId: "<robotId>"
  });
  
  console.log("connect success: " + res.robotId);
  // do something
} catch(err) {
  console.log(err.errText);
}
```

### 获取 SDK 版本号

#### `getVersion() -> {string}`

获取 SDK 版本号

##### 参数

无

##### 返回值  `string`

SDK 版本号字符串

##### 示例

```typescript=1
const version = axRobot.getVersion();
console.log(version);
```

### 设置语言

#### `setLanguage(languge) -> {Promise.<boolean>}`

设置语言

##### 参数

| 名称       | 类型   | 说明                                                       |
| ---------- | ------ | ---------------------------------------------------------- |
| `language` | number | 语言标识<br />1 - 简体中文<br />2 - 英文<br />3 - 繁体中文<br />4 - 日语<br />5 - 韩语 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```typescript=1
...
succcess := await axRobot.setLanguage(1);
if (success) {
  ...
} else {
  ...
}
...
```
---
---
## 地图与位置
### 创建地图

#### `createMap(containerId, backgroundColor opt) -> {Promise.<AXMap>}`

创建地图

#### 参数

| 名称              | 数据类型 | 说明                        | 备注                                                                                           |
| ----------------- | -------- | --------------------------- | ---------------------------------------------------------------------------------------------- |
| `containerId`     | string   | 地图的显示容器 HTML 标签 ID |                                                                                                |
| `backgroundColor` | string   | 可选；地图背景色            |                                                                                                |
| `glyphs`          | string   | 可选；地图字体库            | 1：在 web 端使用，可以使用 http、https 或者相对路径<br/>2：非 web 端，必须使用 http 或者 https |

#### 返回值 `Promise.<AXMap>`

地图实例

#### 示例

```typescript=1
...
const map = await axRobot.createMap("map", "#eeeeee");
...
```
### 切换地图

#### `resetMap(areaId) -> {Promise.<boolean>}`

重设机器人地图区域

##### 参数

| 名称     | 数据类型 | 说明         |
| -------- | -------- | ------------ |
| `areaId` | string   | 地图区域标识 |

##### 返回值 `Promise.<boolean>`

设置是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```typescript=1
...
const success = await axRobot.resetMap("<areaId>");
...
```
### 重新定位

#### `resetPose(mapPose) -> {Promise.<boolean>}`

重设机器人位姿

#### 参数

| 名称             | 数据类型                    | 说明                   | 备注                                                                      |
| ---------------- | --------------------------- | ---------------------- | ------------------------------------------------------------------------- |
| `mapPose`        | [MapPose](#/Define-MapPose) | 位姿                   |                                                                           |
| `isChargingPose` | boolean                     | 可选；是否为充电桩位姿 | **默认为充电桩位姿** <br> **`false`: 机器人当前位姿, `true`: 充电桩位姿** |

#### 返回值 `Promise.<boolean>`

设置是否成功

- `true` - 成功
- `false` - 失败

#### 示例

```typescript
...
const success = await resetPose({
  areaId: "<areaId>",
  x: 0,
  y: 0,
  yaw: 0
});
...
```
### 更新地图

#### `updateMap() -> {Promise.<boolean>}`

更新机器人地图数据

#### 参数

无

#### 返回值 `Promise.<boolean>`

更新是否成功

* `true` - 成功
* `false` - 失败

#### 示例

```typescript=1
...
const success = await axRobot.updateMap();
...
```
### 获取当前区域站点

#### `getPlaceList() -> {any}`

获取当前区域站点列表

#### 参数

无

#### 返回值 `any`

站点列表

#### 示例

```typescript
...
const list = axRobot.getPlaceList();
...
```
### 获取所有站点

#### `getPoiList(req) -> {Promise.<any>}`

获取站点列表

#### 参数

| 名称  | 数据类型                              | 说明     |
| ----- | ------------------------------------- | -------- |
| `req` | [RequestParam](#/Define-RequestParam) | 请求参数 |

#### 返回值 `Promise.<any>`

站点列表

#### 示例

```typescript=1
...
const result = await getPoiList({
  robotId: "<robotId>"
});

console.log(result.count); // 符合条件的 POI 总数量
console.log(result.list); // 站点列表
result.list.forEach(poi => {
  console.log(poi.areaId); // 站点所在区域的标识
  console.log(poi.buildingId); // 站点所在楼宇的标识
  console.log(poi.businessId); // 站点所属业务的标识
  console.log(poi.floor); // 站点所在楼层
  console.log(poi.id); // 站点标识
  console.log(poi.name); // 站点名称
  console.log(poi.type); // 站点类型
  console.log(poi.coordinates); // 站点坐标，格式为 [x, y]；如 [13.411045089526397,-6.95027412476179]
  console.log(poi.yaw); // 站点朝向角度值 单位：度
});
...
```
### 获取机器人绑定的充电桩

#### `getRobotOwnCharges() -> {Promise.<any>}`

获取机器人绑定的充电桩列表

#### 参数

无

#### 返回值 `Promise.<any>`

充电桩列表

#### 示例

```typescript=1
...
const charges = await axRobot.getRobotOwnCharges();

console.log(charges.count); // 充电桩数量
console.log(charges.list); // 充电桩列表
charges.list.forEach(chargingPile => {
  console.log(chargingPile.areaId); // 充电桩所在区域的标识
  console.log(chargingPile.buildingId); // 充电桩所在楼宇的标识
  console.log(chargingPile.businessId); // 充电桩所属业务的标识
  console.log(chargingPile.floor); // 充电桩所在楼层
  console.log(chargingPile.id); // 充电桩标识
  console.log(chargingPile.name); // 充电桩名称
  console.log(chargingPile.coordinate); // 充电桩坐标，格式为 [x, y]；如 [13.411045089526397,-6.95027412476179]
  console.log(chargingPile.yaw); // 充电桩朝向角度值 单位：度
});
...
```
### 获取有效区域列表

#### `getEffectiveAreaList() -> {Promise.<any>}`

获取有效区域列表

#### 参数

无

#### 返回值 `Promise.<any>`

| 字段名称               | 类型   | 说明                                                                   |
| ---------------------- | ------ | ---------------------------------------------------------------------- |
| `status`               | number | 响应状态码<br />200 - 成功<br />400 - 参数错误<br />500 - 服务内部错误 |
| `message`              | string | 响应状态描述                                                           |
| `data`                 | object | 响应数据                                                               |
| `data.effective`       | array  | 有效区域列表 - 实际楼层                                                |
| `data.ineffective`     | array  | 无效区域列表 - 实际楼层                                                |
| `data.effectiveFloorNames`   | array  | 有效区域列表 - 显示楼层                                                |
| `data.ineffectiveFloorNames` | array  | 无效区域列表 - 显示楼层                                                |

```json=1
{
  "status": 200,
  "message": "ok",
  "data": {
    "effective": [-1, 1, 3],
    "ineffective": [-2, 2, 5, 6, 7],
    "effectiveName": [-1, 1, 3],
    "ineffectiveName": [-2, 2, 5, 6, 7]
  }
}
```

#### 示例

```typescript=1
...
const result = await getEffectiveAreaList();
// todo someting
...
```
### 获取机器人区域

#### `getAreaList() -> {Promise.<any>}`

获取区域列表

#### 参数

无

#### 返回值 `Promise.<any>`

区域列表

#### 示例

```typescript
...
const result = await axRobot.getAreaList();

const data = result.data
console.log(data.count); // 地图区域数量
console.log(data.list); // 地图区域列表
data.list.forEach(area => {
  console.log(area.id); // 区域标识
  console.log(area.buildingId); // 区域所属楼宇标识
  console.log(area.businessId); // 区域所属业务标识
  console.log(area.name); // 区域名称
  console.log(area.floor); // 区域在楼层
  console.log(area.createTime); // 区域创建时间
});
...
```
### 获取机器人所属业务标识

#### `getBusinessId(mode) -> {Promise.<string>}`

获取机器人所属业务标识

#### 参数

| 名称   | 类型   | 说明             |
| ------ | ------ | ---------------- |
| `mode` | number | 可选；机器人模式 |

#### 返回值 `Promise.<string>`

业务标识

#### 示例

```typescript=1
...
const businessId = await axRobot.getBusinessId();
...
```
### 获取区域图片

#### `getAreaPic(areaId) -> {Promise.<any>}`

获取区域地图图片

#### 参数

| 名称     | 数据类型 | 说明     |
| -------- | -------- | -------- |
| `areaId` | string   | 区域标识 |

#### 返回值 `Promise.<any>`

区域地图图片数据流

#### 示例

```typescript=1
...
const mapData = await axRobot.getAreaPic("<areaId>");
...
```
### 设置机器人地图轨迹跟踪

#### `setEnableTrack(enable) -> void`

设置机器人运动轨迹跟踪（需地图显示）

#### 参数

| 名称     | 数据类型 | 说明                   |
| -------- | -------- | ---------------------- |
| `enable` | boolean  | 是否跟踪机器人运动轨迹 |

#### 返回值

无

#### 示例

```typescript
...
axRobot.setEnableTrack(true);
...
```
---
## 机器人运动
---

### 开始控制运动

#### `beginControl() -> {void}`

开启机器人移动控制

##### 参数

无

##### 返回值

无

##### 示例

```typescript=1
...
axRobot.beginControl();
...
```
### 结束控制运动

#### `endControl() -> {void}`

关闭机器人移动控制

##### 参数

无

##### 返回值

无

##### 示例

```typescript=1
...
axRobot.endControl();
...
```
### 单步运动

#### `motionFor(type) -> {void}`

机器人运动控制

##### 参数

| 名称   | 数据类型                          | 说明     |
| ------ | --------------------------------- | -------- |
| `type` | [MotionType](#/Define-MotionType) | 运动方式 |

##### 返回值

无

##### 示例

```typescript
...
axRobot.motionFor(MotionType.Forward);
...
```
### 双步运动

#### `motionControl(linearVelocity, angularVelocity) -> {void}`

控制机器人移动

##### 参数

| 名称              | 数据类型 | 说明       |
| ----------------- | -------- | ---------- |
| `linearVelocity`  | number   | 移动线速度 |
| `angularVelocity` | number   | 移动角速度 |

##### 返回值

无

##### 示例

```typescript=1
...
axRobot.motionControl(0.1, 0.2);
...
```
### 设置急停

#### `setEmergency(type) -> {void}`

设置机器人进入急停状态
##### 参数

| 名称   | 数据类型                                | 说明     |
| ------ | --------------------------------------- | -------- |
| `type` | [EmergencyType](#/Define-EmergencyType) | 急停方法 |

##### 返回值

无

##### 示例

```typescript=1
...
axRobot.setEmergency(EmergencyType.Start); // 进入急停状态
...
axRobot.setEmergency(EmergencyType.Stop); // 结束急停状态
...
```
### 定点移动

#### `moveTo(pose) -> {void}`

机器人移动到指定位置

##### 参数

| 名称   | 数据类型              | 说明 |
| ------ | --------------------- | ---- |
| `pose` | [Pose](#/Define-Pose) | 位姿 |

##### 返回值

无

##### 示例

```typescript=1
...
axRobot.moveTo({
  x: 0,
  y: 0,
  yaw: 0
});
...
```
### 回桩充电

#### `goHome(pose) -> {Promise.<boolean>}`

控制机器人回充电桩

##### 参数

| 名称   | 数据类型              | 说明 |
| ------ | --------------------- | ---- |
| `pose` | [Pose](#/Define-Pose) | 位姿 |

	### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```typescript
...
axRobot.goHome({
  x: 0,
  y: 0,
  yaw: 0
});
...
```
### 订阅机器人状态

#### `subscribeRealState(listener) -> {void}`

订阅机器人实时状态

##### 参数

| 名称       | 数据类型                                   | 说明                   |
| ---------- | ------------------------------------------ | ---------------------- |
| `listener` | [OnRobotListner](#/Define-OnRobotListener) | 机器人实时状态订阅回调 |

##### 返回值

无

##### 示例

```typescript=1
...
axRobot.subscribeRealState({
  onStateChanged: state => {
    console.log(state.isManualMode); // 是否推动模式
    console.log(state.isTasking); // 是否正在执行任务
    console.log(state.isCharging); // 是否正在充电
    console.log(state.isRemoteMode); // 是否远程控制
    console.log(state.battery); // 当前电量（百分比）
    console.log(state.robotId); // 机器人标识
    console.log(state.speed); // 当前速度（m/s）
    console.log(state.areaId); // 当前区域ID
    console.log(state.isEmergencyStop); // 是否急停状态
    console.log(state.x); // 位置坐标的 x 分量
    console.log(state.y); // 位置坐标的 y 分量
    console.log(state.yaw); // 当前角度（弧度）
    console.log(state.locQuality); // 当前定位质量（0-100）
    console.log(state.hasObstruction); // 当前是否存在障碍物
    console.log(state.errors); // 故障码
    console.log(state.isGoHome); // 是否正在回桩充电中
    console.log(state.timestamp); // 机器人状态的时间戳
    
    // do something
  }
});
...
```
### 获取机器人当前状态

#### `getState() -> {Promise.<any>}`

单次获取机器人的当前状态

##### 参数

无

##### 返回值 `Promise.<any>`

机器人当前状态

##### 示例

```typescript=1
...
const state = await axRobot.getState();
console.log(state.isManualMode); // 是否推动模式
console.log(state.isTasking); // 是否正在执行任务
console.log(state.isCharging); // 是否正在充电
console.log(state.isRemoteMode); // 是否远程控制
console.log(state.battery); // 当前电量（百分比）
console.log(state.robotId); // 机器人标识
console.log(state.speed); // 当前速度（m/s）
console.log(state.areaId); // 当前区域ID
console.log(state.isEmergencyStop); // 是否急停状态
console.log(state.x); // 位置坐标的 x 分量
console.log(state.y); // 位置坐标的 y 分量
console.log(state.yaw); // 当前角度（弧度）
console.log(state.locQuality); // 当前定位质量（0-100）
console.log(state.hasObstruction); // 当前是否存在障碍物
console.log(state.errors); // 故障码
console.log(state.isGoHome); // 是否正在回桩充电中
console.log(state.timestamp); // 机器人状态的时间戳

// do something
...
```
### 设置速度

#### `setSpeed(speed) -> {Promise.<boolean>}`

设置机器人移动速度

##### 参数

| 名称    | 数据类型 | 说明                  |
| ------- | -------- | --------------------- |
| `speed` | number   | 移动速度，单位：米/秒 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```typescript=1
...
const success = await axRobot.setSpeed(0.5);
...
```
### 设置音量

#### `setVolume(volume, mode) -> {Promise.<boolean>}`

设置机器人音量

##### 参数

| 名称     | 数据类型 | 说明                                   |
| -------- | -------- | -------------------------------------- |
| `volume` | number   | 音量，取值范围 0~100                   |
| `mode`   | number   | 执行端模式<br/>1 - 上位机<br/>2 - 底盘 |

##### 返回值 `Promise.<boolean>`

设置是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```typescript=1
...
const success = await axRobot.setVolume(50, 1);
...
```
### 关闭背景音乐

#### `stopPlayAudio(mode) -> {Promise.<boolean>}`

关闭背景音乐

##### 参数

| 名称   | 类型   | 说明                     |
| ------ | ------ | ------------------------ |
| `mode` | number | 1 - 上位机<br />2 - 底盘 |

##### 返回值 `Promise.<boolean>`

是否成功

* true - 成功
* false - 失败

##### 示例

```typescript=1
...
const success = await axRobot.stopPlayAudio(1);
...
```
### 设置音频播报

#### `setPlayAudio(playAudio) -> {Promise.<boolean>}`

设置音频播报

##### 参数

| 名称   | 类型   | 说明                     |
| ------ | ------ | ------------------------ |
| `playAudio` | [PlayAudio](#/Define-PlayAudio) | 播报音频 |

##### 返回值 `Promise.<boolean>`

是否成功

* true - 成功
* false - 失败

##### 示例

```typescript=1
...
let playAudio = {
    mode: 1,
    url: "",
    audioId: "38001",
    volume: 10,
    interval: -1,
    num: 1,
    duration: 5
}
const success = await axRobot.setPlayAudio(playAudio);
...
```
### 清除车轮过载

#### `removeWheelOverload() -> {Promise.<boolean>}`

清除车轮过载

##### 参数

无

##### 返回值 `Promise.<boolean>`

是否成功

* true - 成功
* false - 失败

##### 示例

```typescript=1
...
const success = await axRobot.removeWheelOverload();
...
```
### 获取机器人标识

#### `getRobotId() -> {string}`

获取当前连接机器人的标识

##### 参数

无

##### 返回值 `string`

机器人标识

##### 示例

```typescript=1
...
const robotId = axRobot.getRobotId();
...
```
### 重启机器人

#### `restartRobot() -> {Promise.<boolean>}`

重新启动机器人

##### 参数

无

##### 返回值 `Promise.<boolean>`

设置是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```typescript=1
...
const success = await axRobot.restartRobot();
...
```
### 设置全局定位

#### `setGlobalPosition() -> {Promise.<boolean>}`

设置机器人全局位置

##### 参数

无

##### 返回值 `Promise.<boolean>`

设置是否可信

* `true` - 可信
* `false` - 不可信

##### 示例

```typescript=1
...
const success = await axRobot.setGlobalPosition();
...
```
### 设置服务器信息

#### `setServerInfos(serverInfo) -> {Promise.<boolean>}`

设置机器人连接的服务信息

##### 参数

| 名称         | 类型                              | 说明       |
| ------------ | --------------------------------- | ---------- |
| `serverInfo` | [ServerInfo](#/Define-ServerInfo) | 服务器信息 |

##### 返回值 `Promise.<boolean>`

是否成功

- true - 成功
- false - 失败

##### 示例

```typescript=1
...
let serverInfo = {
    ip: "http://127.0.0.1:8080/",
    type: -1,
    offline: 0
}
const success = await axRobot.setServerInfos(serverInfo);
...
```
### 设置wifi

#### `setWifi(ssId, password) -> {Promise.<boolean>}`

设置机器人底盘wifi

##### 参数

| 名称       | 类型   | 说明    |
| ---------- | ------ | ------- |
| `ssId`     | string | wifi 名 |
| `password` | string | 密码    |

##### 返回值 `Promise.<boolean>`

是否成功

- true - 成功
- false - 失败

##### 示例

```typescript=1
...
const success = await axRobot.setWifi("test-wifi", "123456");
...
```
### 设置网络模式

####  `setRouteMode(mode) -> {Promise.<boolean>}`

设置机器人上网模式

#### # 参数

| 名称   | 类型   | 说明                     |
| ------ | ------ | ------------------------ |
| `mode` | number | 网络类型<br/> 0: 头壳供网<br/> 1: 底盘wifi供网<br/> 2: 底盘4G供网<br/> 3: 底盘供网 |

#### ## 返回值 `Promise.<boolean>`

是否成功

* true - 成功
* false - 失败

#### ## 示例

```typescript=1
...
const success = await axRobot.setRouteMode(0);
...
```
### 获取网络模式

#### `getRouteMode() -> {Promise.<string>}`

获取机器人网络模式

##### 参数

无

##### 返回值 `Promise.<string>`

网络模式

##### 示例

```typescript=1
const mode = await axRobot.getRouteMode();
console.log(mode); 
```

> * **说明：** 返回值：etho_first: "头壳WIFI供网"/"头壳4G供网"(可根据头壳是否连接wifi,自行判断), wlan0_first: "底盘WIFI供网", usbo_first: "底盘4G供网"

## 硬件控制
### 喷雾器控制

#### 方法

#### `openSprayer(gear) → {Promise.<boolean>}`

打开喷雾器

##### 参数

| 名称   | 类型   | 说明 |
| ------ | ------ | ---- |
| `gear` | number | 档位 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
const success = await axRobot.openSprayer("<gear>");
...
```



#### `closeSprayer() → {Promise.<boolean>}`

关闭喷雾器
##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
const success = await axRobot.closeSprayer();
...
```
### 箱门控制

#### 方法

#### `openBoxDoor(doorIds, mode) → {Promise.<boolean>}`

打开箱门

##### 参数

| 名称      | 类型     | 必填 | 说明                                      |
| --------- | -------- | ---- | ----------------------------------------- |
| `doorIds` | number[] | 是   | 箱门号列表，取值范围：1~4。               |
| `mode`    | number   | 否   | 执行端模式：1=上位机，2=底盘；默认值：1。 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
// 打开1号箱门
const success = await axRobot.openBoxDoor([1], 1);
...
```



#### `closeBoxDoor(doorIds, mode) → {Promise.<boolean>}`

关闭箱门

##### 参数

| 名称      | 类型     | 必填 | 说明                                      |
| --------- | -------- | ---- | ----------------------------------------- |
| `doorIds` | number[] | 是   | 箱门号列表，取值范围：1~4。               |
| `mode`    | number   | 否   | 执行端模式：1=上位机，2=底盘；默认值：1。 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
// 关闭2号箱门
const success = await axRobot.closeBoxDoor([2], 1);
...
```
### 灯带控制

#### 方法

#### `openLightBelt(lightBelt) → {Promise.<boolean>}`

打开灯带

##### 参数

| 名称        | 类型                            | 说明 |
| ----------- | ------------------------------- | ---- |
| `lightBelt` | [LightBelt](#/Define-LightBelt) | 档位 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
let lightBelt = {
  mode: 1,
  color: LightColor.Green,
  indexs: [
    { index: 0, num: 6 }
  ]
}
const success = await axRobot.openLightBelt(lightBelt);
...
```



#### `closeLightBelt(lightBelt) → {Promise.<boolean>}`

关闭灯带
##### 参数

| 名称        | 类型                            | 说明 |
| ----------- | ------------------------------- | ---- |
| `lightBelt` | [LightBelt](#/Define-LightBelt) | 档位 |
##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
let lightBelt = {
	mode: 1,
  color: LightColor.Green,
	indexs: [
    { index: 0, num: 6 }
  ]
}
const success = await axRobot.closeLightBelt(lightBelt);
...
```

## 动作任务
### 订阅任务状态

#### 方法

#### `subscribeTaskState(listener) -> {void}`

订阅任务状态。

##### 参数

| 名称       | 类型                                      | 说明         |
| ---------- | ----------------------------------------- | ------------ |
| `listener` | [OnTaskListener](#/Define-OnTaskListener) | 任务状态回调 |

##### 返回值 `void`

##### 示例

```javascript=1
...
axRobot.subscribeTaskState({
  onTaskChanged: (state: any) => {
    console.log(state.actType); // 任务状态动作类型 1000-任务开始  14-出发  16-到达  40-等待交互  1001-任务完成
    console.log(state.data); // 具体任务状态数据
  }
});
...
```
### 开始执行任务

#### 方法

#### `startTask(task) -> {Promise.<boolean>}`

开始执行任务。

##### 参数

| 名称   | 类型                          | 说明     |
| ------ | ----------------------------- | -------- |
| `task` | [TaskInfo](#/Define-TaskInfo) | 任务信息 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

#### 示例

```javascript=1
...
let task = {
  name: "多点送餐",
  runNum: 1,
  taskType: 2,
  runType: 21,
  pts: [
    {
      x: 0.11,
      y: 1.22,
      yaw: 89, 
      areaId: "xxxxxxxxxxxxxx",
      type: -1,
      ext: {},
      stepActs: [
        {
          type: ActionType.PlayAudio,
          data: {...}
        },
        ...
      ]
    },
    ...
  ]
}
const success = await axRobot.startTask(task);
...
```
### 暂停任务

#### 方法

#### `pauseTask() -> {Promise.<boolean>}`

暂停正在执行的任务。

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
const success = await axRobot.pauseTask();
...
```
### 继续任务

#### 方法

#### `continueTask() -> {Promise.<boolean>}`

继续正在执行的任务（主要针对人机交互动作而暂停的任务）。

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
const success = await axRobot.continueTask();
...
```
### 取消任务

#### 方法

#### `cancelTask() -> {Promise.<boolean>}`

取消当前正在执行的任务。

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
const success = await axRobot.cancelTask();
...
```
### 恢复任务

#### `resumeTask() -> {Promise.<boolean>}`

恢复任务

##### 参数

无

##### 返回值

是否执行成功

* true - 成功
* false - 失败

##### 示例

```typescript=1
...
const success = await resumeTask();
...
```
### 获取当前任务

#### `getCurrentTask() -> {Promise.<any>}`

获取当前正在执行的任务信息。

##### 返回值 `Promise.<any>`

| 名称   | 类型 | 说明     |
| ------ | ---- | -------- |
| `task` | any  | 任务信息 |

##### 示例

```javascript=1
...
let task = await axRobot.getCurrentTask();
console.log(task.isCancel); // 任务是否已取消
console.log(task.runType); // 运行类型；0-定时消杀 1-临时消消杀 20-快捷送餐 21-多点送餐 22-引领 23-巡游 24-返航 25-回桩充电
console.log(task.businessId); // 任务所属业务标识
console.log(task.robotId); // 机器人标识
console.log(task.buildingId); // 楼宇标识
console.log(task.isExcute); // 是否已执行
console.log(task.taskType); // 任务类型；0-消杀  1-回桩充电  2-餐厅
console.log(task.taskPts); // 任务节点信息，具体参考开始执行任务说明
console.log(task.createTime); // 任务创建时间
console.log(task.runNum); // 任务运行次数
console.log(task.name); // 任务名称
console.log(task.busiType); // 业务类型
console.log(task.isDel); // 是否已删除
console.log(task.taskId); // 任务标识
...
```
### 更新任务

#### `updateTask(taskId, pts) -> {Promise.<boolean>}`

更新任务。

##### 参数

| 名称     | 类型   | 说明                                          |
| -------- | ------ | --------------------------------------------- |
| `taskId` | string | 任务标识                                      |
| `pts`    | Array  | 任务点列表；参考开始执行任务的 `taskPts` 参数 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...

const success = await axRobot.updateTask("<taskId>", <pts>);
...
```
### 重新开始任务

#### 方法

#### `restartTask(taskId) -> {Promise.<boolean>}`

重新开始已暂停或结束的任务。

##### 参数

| 名称     | 类型   | 说明     |
| -------- | ------ | -------- |
| `taskId` | string | 任务标识 |

##### 返回值 `Promise.<boolean>`

是否成功

* `true` - 成功
* `false` - 失败

##### 示例

```javascript=1
...
const success = await axRobot.restartTask("<taskId>");
...
```

## 巡游路线
### 设置/更新巡游路线

#### `saveCruise(cruiseInfo) -> {Promise<boolean>}`

设置/更新巡游路线

##### 参数

| 名称         | 类型                              | 说明         |
| ------------ | --------------------------------- | ------------ |
| `cruiseInfo` | [CruiseInfo](#/Define-CruiseInfo) | 巡游路线信息 |

##### 返回值 `Promise.<boolean>`

是否成功

- true - 成功
- false - 失败

##### 示例

```typescript=1
...
let cruiseInfo = {
    id: 12,
    name: "test-cruise",
    businessId: "",
    sites: [{
        poiId: "6423afdb1162805312f27a75",
        poiName: "test-poi"
    }],
    remark: ""
}
const success = await axRobot.saveCruise(cruiseInfo);
...
```
### 获取巡游路线

#### `getCruises() -> {Promise<any>}`

获取巡游路线

##### 参数

| 名称         | 类型   | 说明               |
| ------------ | ------ | ------------------ |
| `businessId` | string | 可选; 业务标识 |

##### 返回值 `Promise.<any>`

| 名称      | 类型 | 说明     |
| --------- | ---- | -------- |
| `result` | any  | 巡游信息 |

##### 示例

```typescript=1
...
const result = await axRobot.getCruises(cruiseInfo);
console.log(result.status)
console.log(result.data)
let cruise = result.data[0]
console.log(cruise.id)
console.log(cruise.name)
console.log(cruise.businessId)
console.log(cruise.sites)
...
```
### 删除巡游路线
#### `deleteCruise(ids) -> {Promise<boolean>}`

删除巡游路线

##### 参数

| 名称  | 类型     | 说明             |
| ----- | -------- | ---------------- |
| `ids` | number[] | 巡游路线标识集合 |

##### 返回值 `Promise.<boolean>`

是否成功

- true - 成功
- false - 失败

##### 示例

```typescript=1
...
const success = await axRobot.deleteCruise(ids); 
...
```
### 同步云端巡游路线

#### `syncCruiseCloud(businessId) -> {Promise<boolean>}`

同步云端巡游路线

##### 参数

| 名称         | 类型   | 说明     |
| ------------ | ------ | -------- |
| `businessId` | string | 业务标识 |

##### 返回值 `Promise.<boolean>`

是否成功

- true - 成功
- false - 失败

##### 示例

```typescript=1
...
const success = await axRobot.syncCruiseCloud(businessId);
...
```
### 本地上传到云端巡游路线

#### `syncCruiseLocal() -> {Promise<boolean>}`

本地上传到云端巡游路线

##### 参数

无

##### 返回值 `Promise.<boolean>`

是否成功

- true - 成功
- false - 失败

##### 示例

```typescript=1
...
const success = await axRobot.syncCruiseLocal();
...
```

## 地图操作
### 地图交互

#### `setAreaMap(areaId) -> {void}`

设置区域地图

##### 参数

| 名称     | 数据类型 | 说明         |
| -------- | -------- | ------------ |
| `areaId` | string   | 地图区域标识 |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.setAreaMap("<areaId>");
...
```

#### `setMapCenter(coordinates) -> {void}`

设置地图中心点

##### 参数

| 名称          | 数据类型      | 说明              |
| ------------- | ------------- | ----------------- |
| `coordinates` | array<number> | 中心点坐标 [x, y] |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.setMapCenter([0, 0]);
...
```

#### `zoomTo(zoom) -> {void}`

设置地图缩放级别

##### 参数

| 名称   | 数据类型 | 说明                        |
| ------ | -------- | --------------------------- |
| `zoom` | number   | 地图缩放级别，取值范围 0~22 |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.zoomTo(10);
...
```

#### `fly(coordinates) -> {void}`

地图飞至某点

##### 参数

| 名称          | 数据类型      | 说明              |
| ------------- | ------------- | ----------------- |
| `coordinates` | array<number> | 目标点坐标 [x, y] |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.fly([0, 0]);
...
```

#### `getCurrentPointPosition(featureId) -> {object}`

获取当前选中点位姿

##### 参数

| 名称        | 数据类型 | 说明   |
| ----------- | -------- | ------ |
| `featureId` | string   | 点标识 |

##### 返回值 `object`

位姿信息

* `x` - 坐标 x 分量
* `y` - 坐标 y 分量
* `yaw` - 朝向角

##### 示例

```typescript=1
...
const pose = axMap.getCurrentPointPosition("<featureId>");

console.log(pose); // {x:1, y: 2, yaw: 3}
...
```

#### `getFeature(id) -> {object}`

根据标识获取 feature 信息

##### 参数

| 名称 | 数据类型 | 说明         |
| ---- | -------- | ------------ |
| `id` | string   | feature 标识 |

##### 返回值 `object`

feature 信息；结构参考 [https://geojson.org/](https://geojson.org/)

##### 示例

```typescript=1
...
const feature = axMap.getFeature("<featureId>");
...
```

#### `getPlaceList() -> {any}`

获取所有位置点

##### 参数

无

##### 返回值 `any`

位置点列表；结构参考 [https://geojson.org/](https://geojson.org/)

##### 示例

```typescript=1
...
const list = axMap.getPlaceList();
...
```

#### `setClickMapCallback(callback) -> {void}`

设置点击地图回调方法

##### 参数

| 名称       | 数据类型 | 说明     |
| ---------- | -------- | -------- |
| `callback` | function | 回调方法 |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.setClickMapCallback(val => {
  console.log(val.type); // 固定为 'LayerPoint'
  console.log(val.data); // 被点击的元素，数据结构参考 GeoJSON
});
...
```

#### `setSelectedFeatures(featureId) -> {void}`

根据标识选中地图中的 feature

##### 参数

| 名称        | 数据类型 | 说明                                      |
| ----------- | -------- | ----------------------------------------- |
| `featureId` | string   | feature 标识，多个 feature 标识用逗号分隔 |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.setSelectedFeatures("<featureId>");
...
```
### 叠加物操作

#### `addPoint(coordinates, properties opt) -> {string}`

向地图中添加点

##### 参数

| 名称          | 数据类型 | 说明             |
| ------------- | -------- | ---------------- |
| `coordinates` | number[] | 点坐标 [x, y]    |
| `properties`  | object   | 可选；自定义属性 |

##### 返回值 `string`

添加点的 feature 标识

##### 示例

```typescript
...
axMap.addPoint([0, 0], {
  name: "test", // 名称
  color: "#f00", // 颜色
  radius: 2, // 半径，单位：像素
  yaw: 0, // 朝向角度
  enableSelect: true // 是否允许选择
});
...
```

#### `addLine(coordinates, properties opt) -> {string}`

向地图中添加线

##### 参数

| 名称          | 数据类型 | 说明             |
| ------------- | -------- | ---------------- |
| `coordinates` | array[]  | 线上的点坐标数组 |
| `properties`  | object   | 可选；自定义属性 |

##### 返回值 `string`

添加线的 feature 标识

##### 示例

```typescript
...
axMap.addLine([[0, 0], [10, 10], {
  color: "#f00", // 颜色
  width: 2, // 宽度，单位：像素
  dash: 'dash' // 虚线
});
...
```

#### `addMarker(imgSrc, coordinates, yaw) -> {any}`

向地图中添加 marker

##### 参数

| 名称          | 数据类型 | 说明        |
| ------------- | -------- | ----------- |
| `imgSrc`      | string   | 图片地址    |
| `coordinates` | number[] | 坐标 [x, y] |
| `yaw`         | number   | 朝向角度    |

##### 返回值 `any`

marker 对象

##### 示例

```typescript
...
const marker = axMap.addMarker("<imgSrc>", [0, 0], 0);
...
```

#### `setMarkerProperties(marker, coordinates, yaw) -> {void}`

设置 marker 属性

##### 参数

| 名称          | 数据类型 | 说明          |
| ------------- | -------- | ------------- |
| `marker`      | any      | marker 对象   |
| `coordinates` | number[] | 新坐标 [x, y] |
| `yaw`         | number   | 新的朝向角度  |

##### 返回值

无

##### 示例

```typescript
...
axMap.setMarkerProperties(marker, [1, 1], 0);
...
```

#### `removeMarker(marker) -> {void}`

从地图中删除 marker

##### 参数

| 名称     | 数据类型 | 说明        |
| -------- | -------- | ----------- |
| `marker` | any      | Marker 对象 |

##### 返回值

无

##### 示例

```typescript
...
axMap.removeMarker(marker);
...
```
### 地图编辑

#### `clearAreaMap() -> {void}`

清除区域地图

##### 参数

无

##### 返回值

无

##### 示例

```typescript=1
...
axMap.clearAreaMap();
...
```

#### `clearFeature() -> {void}`

清空地图数据

##### 参数

无

##### 返回值

无

##### 示例

```typescript=1
...
axMap.clearFeature();
...
```

#### `deleteFeature(id) -> {void}`

删除指定标识的 feature

##### 参数

| 名称 | 数据类型 | 说明         |
| ---- | -------- | ------------ |
| `id` | string   | feature 标识 |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.deleteFeature("<featureId>");
...
```

#### `editPose(coordinates, properties opt) -> {void}`

设置当前点位姿

##### 参数

| 名称           | 数据类型      | 说明             |
| -------------- | ------------- | ---------------- |
| `coordinates` | array<number> | 坐标 [x, y]      |
| `properties`   | object        | 可选；自定义属性 |

##### 返回值

无

##### 示例

```typescript=1
...
axMap.editPose([0, 0]);
...
```

#### `endEditPose() -> {object}`

取消设置当前点位姿

##### 参数

无

##### 返回值 `object`

编辑后的位姿

##### 示例

```typescript=1
...
const post = axMap.endEditPose();
...
```
### 其他

#### `beautifyMapImg(imgUrl, obstacle, throughArea, other) -> {Promise.<string>}`

美化地图图片

##### 参数

| 名称          | 数据类型 | 说明                                                       |
| ------------- | -------- | ---------------------------------------------------------- |
| `imgUrl`      | string   | 源图片地址                                                 |
| `obstacle`    | object   | 障碍物 RGBA颜色值<br/>示例：`{r: 42, g:124, b:128, a:255}` |
| `throughArea` | object   | 可通行区载 RGBA 颜色值                                     |
| `other`       | object   | 其他区域 RGBA 颜色值                                       |

##### 返回值 `Promise.<string>`

美化后的图片地址

##### 示例

```typescript=1
...
const newImg = await axMap.beautifyMapImg("<imgUrl>", {...}, {...}, {...});
...
```

#### `project(coordinates) -> {array.<number>}`

将地图坐标转换为像素偏移

##### 参数

| 名称          | 数据类型      | 说明            |
| ------------- | ------------- | --------------- |
| `coordinates` | array<number> | 地图坐标 [x, y] |

##### 返回值 `array.<number>`

转换后的像素偏移

##### 示例

```typescript=1
...
const pixel = axMap.project([0, 0]);
...
```

#### `destroy() -> {void}`

销毁地图对象

##### 参数

无

##### 返回值

无

##### 示例

```typescript=1
...
axMap.destroy();
...
```

## 数据统计
### 总统计数据

#### `getStatisticsTotal() -> {Promise<any>}`

总统计数据

##### 参数

| 名称         | 类型   | 说明               |
| ------------ | ------ | ------------------ |
| `statisticsTotal` | [StatisticsTotal](#/Define-StatisticsTotal) |  |

##### 返回值 `Promise.<any>`

| 名称      | 类型 | 说明     |
| --------- | ---- | -------- |
| `result` | any  | 统计信息 |

##### 示例

```typescript=1
...
const result = await axRobot.getStatisticsTotal(statisticsTotal);
console.log(result)
...
```
### 单任务统计

#### `getSingleTaskStatistics() -> {Promise<any>}`

单任务统计

##### 参数

| 名称         | 类型   | 说明               |
| ------------ | ------ | ------------------ |
| `singleTaskStatistics` | [SingleTaskStatistics](#/Define-SingleTaskStatistics) |  |

##### 返回值 `Promise.<any>`

| 名称      | 类型 | 说明     |
| --------- | ---- | -------- |
| `result` | any  | 统计信息 |

##### 示例

```typescript=1
...
const result = await axRobot.getSingleTaskStatistics(singleTaskStatistics);
console.log(result)
...
```
### 任务统计

#### `getTaskStatistics() -> {Promise<any>}`

任务统计

##### 参数

| 名称         | 类型   | 说明               |
| ------------ | ------ | ------------------ |
| `taskStatistics` | [TaskStatistics](#/Define-TaskStatistics) |  |

##### 返回值 `Promise.<any>`

| 名称      | 类型 | 说明     |
| --------- | ---- | -------- |
| `result` | any  | 统计信息 |

##### 示例

```typescript=1
...
const result = await axRobot.getTaskStatistics(taskStatistics);
console.log(result)
...
```

## 数据定义

### ActionType

任务动作类型

#### 枚举

| 值                         | 说明                                                     |
| -------------------------- | -------------------------------------------------------- |
| `ActionType.None`          | 无                                                       |
| `ActionType.PlayAudio`     | 播放声音<br/>[参数](#/Define-ActionData-PlayAudio)       |
| `ActionType.OpenDoor`      | 开箱门<br/>[参数](#/Define-ActionData-OpenDoor)          |
| `ActionType.Pause`         | 动作暂停<br/>[参数](#/Define-ActionData-Pause)           |
| `ActionType.GearOperation` | 喷雾器动作<br/>[参数](#/Define-ActionData-GearOperation) |
| `ActionType.StopAudio`     | 停止播放声音<br/>[参数](#/Define-ActionData-StopAudio)   |
| `ActionType.OpenLight`     | 打开灯带<br/>[参数](#/Define-ActionData-OpenLight)       |
| `ActionType.CloseLight`    | 关闭灯带<br/>[参数](#/Define-ActionData-CloseLight)      |
| `ActionType.TaskStart`     | 任务开始<br/>[参数](#/Define-ActionData-TaskStart)       |
| `ActionType.TaskEnd`       | 任务结束<br/>[参数](#/Define-ActionData-TaskEnd)         |

### ActionData

#### ActionData - PlayAudio

播放音频动作参数

##### 属性

| 名称       | 数据类型 | 说明                                                         |
| ---------- | -------- | ------------------------------------------------------------ |
| `audioId`  | string   | 可选；<br/>本地音频资源标识，默认为文件名                    |
| `url`      | string   | 可选；<br/>音频在线 URL                                      |
| `volume`   | number   | 音量；0~100                                                  |
| `mode`     | number   | 执行模式；<br/>1 - 上位机执行<br/>2 - 底盘执行               |
| `interval` | number   | 循环播放间隔时间；单位：秒<br/>-1 表示只播放一次             |
| `num`      | number   | 可选；播放次数                                               |
| `duration` | number   | 可选；总播放时长；单位：秒<br/>如果同时设置了 `num` 参数则以 `num` 参数设置为准 |
| `channel`  | number   | 播放声道；<br/>1 - 普通音乐<br/>2 - 背景音乐<br/>底盘不支持多声道播放 |

##### 示例

```typescript
{
  "type": ActionType.PlayAudio,
  "data": {
    "audioId": "3111001",
    "volume": 50,
    "mode": 1,
    "interval": 20,
    "num": 10,
    "channel": 1
  }
}
```
#### ActionData - StopAudio

停止播放音频动作参数

##### 属性

| 名称      | 数据类型 | 说明                                                         |
| --------- | -------- | ------------------------------------------------------------ |
| `mode`    | number   | 执行模式；<br/>1 - 上位机执行<br/>2 - 底盘执行               |
| `channel` | number   | 播放声道；<br/>1 - 普通音乐<br/>2 - 背景音乐<br/>底盘不支持多声道播放 |

##### 示例

```typescript
{
  "type": ActionType.StopAudio,
  "data": {
    "mode": 1,
    "channel": 1
  }
}
```
#### ActionData - OpenDoor

打开箱门动作参数

##### 属性

| 名称      | 数据类型 | 说明                                           |
| --------- | -------- | ---------------------------------------------- |
| `mode`    | number   | 执行模式；<br/>1 - 上位机执行<br/>2 - 底盘执行 |
| `doorIds` | number[] | 舱门编号；顺序从上到下从左到右依次为1,2,3,4    |

##### 示例

```typescript
{
  "type": ActionType.OpenDoor,
  "data": {
    "mode": 1,
    "doorIds": [1]
  }
}
```
#### ActionData - CloseDoor

关闭箱门动作参数

##### 属性

| 名称      | 数据类型 | 说明                                           |
| --------- | -------- | ---------------------------------------------- |
| `mode`    | number   | 执行模式；<br/>1 - 上位机执行<br/>2 - 底盘执行 |
| `doorIds` | number[] | 舱门编号；顺序从上到下从左到右依次为1,2,3,4    |

##### 示例

```typescript
{
  "type": ActionType.CloseDoor,
  "data": {
    "mode": 1,
    "doorIds": [1]
  }
}
```
#### ActionData - Pause

暂停动作参数

##### 属性

| 名称        | 数据类型 | 说明                               |
| ----------- | -------- | ---------------------------------- |
| `pauseTime` | number   | 暂停时间，单位：秒<br/>0表示不暂停 |

##### 示例

```typescript
{
  "type": ActionType.Pause,
  "data": {
    "pauseTime": 20
  }
}
```
#### ActionData - GearOperation

喷雾器操作动作参数

##### 属性

| 名称      | 数据类型 | 说明                                               |
| --------- | -------- | -------------------------------------------------- |
| `subType` | number   | 喷雾动作参数；<br/>0:关喷雾，1-5 设置档位,打开喷雾 |

##### 示例

```typescript
{
  "type": ActionType.GearOperation,
  "data": {
    "subType": 2
  }
}
```
#### ActionData - OpenLight

打开灯带动作参数动作参数

##### 属性

| 名称     | 数据类型                          | 说明                                           |
| -------- | --------------------------------- | ---------------------------------------------- |
| `mode`   | number                            | 执行模式；<br/>1 - 上位机执行<br/>2 - 底盘执行 |
| `color`  | [LightColor](#/Define-LightColor) | 灯带颜色                                       |
| `indexs` | [LightIndex](#/Define-LightIndex) | 可选；分段显示，目前最多支持分4段              |

##### 示例

```typescript
{
  "type": ActionType.OpenLight,
  "data": {
    "mode": 1,
    "color": LightColor.Green,
    "indexs": [
      {
        "index": 0,
        "num": 10
      }
    ]
  }
}
```
#### ActionData - CloseLight

关闭灯带动作参数

##### 属性

| 名称     | 数据类型                          | 说明                                           |
| -------- | --------------------------------- | ---------------------------------------------- |
| `mode`   | number                            | 执行模式；<br/>1 - 上位机执行<br/>2 - 底盘执行 |
| `indexs` | [LightIndex](#/Define-LightIndex) | 可选；分段显示，目前最多支持分4段              |

##### 示例

```typescript
{
  "type": ActionType.OpenLight,
  "data": {
    "mode": 1,
    "indexs": [
      {
        "index": 0,
        "num": 10
      }
    ]
  }
}
```
#### ActionData - TaskStart

开始任务动作参数

##### 属性

| 名称     | 数据类型 | 说明     |
| -------- | -------- | -------- |
| `taskId` | string   | 任务标识 |

##### 示例

```typescript
{
  "type": ActionType.TaskStart,
  "data": {
    "taskId": "152afafb-a682-4d3c-934a-1099b3aa35e3"
  }
}
```
#### ActionData - TaskEnd

任务结束动作参数

##### 属性

| 名称     | 数据类型 | 说明     |
| -------- | -------- | -------- |
| `taskId` | string   | 任务标识 |

##### 示例

```typescript
{
  "type": TaskType.TaskEnd,
  "data": {
    "taskId": "b4ddea09-2448-4db5-a580-47ae763f9693"
  }
}
```


### BaseAction

任务节点动作信息

#### 属性

| 名称   | 数据类型                          | 说明     |
| ------ | --------------------------------- | -------- |
| `type` | [ActionType](#/Define-ActionType) | 动作类型 |
| `data` | object                            | 动作参数 |

### EmergencyType

机器人急停方式

#### 枚举

| 值                    | 说明               |
| --------------------- | ------------------ |
| `EmergencyType.Stop`  | 机器人结束急停状态 |
| `EmergencyType.Start` | 机器人进入急停状态 |

### LightBelt

灯带控制

#### 属性

| 名称     | 数据类型                            | 说明                         |
| -------- | ----------------------------------- | ---------------------------- |
| `mode`   | number                              | 执行端模式，1-上位机，2-底盘 |
| `color`  | [LightColor](###LightColor)   | 灯带颜色，见LightColor       |
| `indexs` | [LightIndex](#/Define-LightIndex)[] | 分段灯带数组                 |

### LightColor

灯带颜色

#### 枚举

| 值                  | 说明 |
| ------------------- | ---- |
| `LightColor.Red`    | 红色 |
| `LightColor.Green`  | 绿色 |
| `LightColor.Blue`   | 蓝色 |
| `LightColor.Yellow` | 黄色 |

### LightIndex

分段灯带

#### 属性

| 名称    | 数据类型 | 说明         |
| ------- | -------- | ------------ |
| `index` | number   | 灯带灯珠索引 |
| `num`   | number   | 灯带灯珠数   |

### MapPose

地图位姿

#### 属性

| 名称     | 数据类型 | 说明         |
| -------- | -------- | ------------ |
| `areaId` | string   | 地图区域标识 |

#### 继承自

[Pose](#Define-Pose)

### MotionType

机器人运动类型

#### 枚举

| 值                     | 说明                     |
| ---------------------- | ------------------------ |
| `MotionType.Forward`   | 机器人前进，属无避障运动 |
| `MotionType.Back`      | 机器人后退，属无避障运动 |
| `MotionType.TurnLeft`  | 机器人左转，属无避障运动 |
| `MotionType.TurnRight` | 机器人右转，属无避障运动 |
| `MotionType.Cancel`    | 机器人停止运动           |
| `MotionType.Auto`      | 机器人运动模式           |
| `MotionType.Manual`    | 机器人推动模式           |

### OnRobotListener

机器人状态订阅回调

#### 属性

| 名称            | 数据类型 | 说明               |
| --------------- | -------- | ------------------ |
| `onStateChange` | function | 机器人状态变化回调 |

### OnTaskListener

任务状态订阅回调

#### 属性

| 名称            | 数据类型 | 说明             |
| --------------- | -------- | ---------------- |
| `onTaskChanged` | function | 任务状态变化回调 |

### POI 类型

| 值   | 类型名称 |
| ---- | -------- |
| `1` | 快餐 |
| `2` | 饮品店 |
| `3` | 其他 |
| `4` | 公司 |
| `5` | 住宅 |
| `6` | 电梯 |
| `7` | 闸机 |
| `8` | 自动门 |
| `9` | 充电桩 |
| `10` | 待命点 |
| `11` | 桌号 |
| `12` | 包间 |
| `13` | 吧台 |
| `14` | 打包区 |
| `15` | 出餐口 |
| `16` | 大堂 |
| `17` | 餐饮 |
| `18` | 商店 |
| `19` | 前台 |
| `20` | 门牌号 |
| `22` | 工位号 |
| `21` | 房间号 |
| `23` | 货柜出货点 |
| `24` | 货柜待命点 |
| `25` | 途径点 |
| `26` | 消杀点 |
| `28` | 候梯点 |
| `29` | 调度点 |
| `30` | 配送站点 |

### Pose

位姿

#### 属性

| 名称    | 数据类型 | 说明              |
| ------- | -------- | ----------------- |
| `x`     | number   | 位置坐标的 x 分量 |
| `y`     | number   | 位置坐标的 y 分量 |
| `yaw`   | number   | 朝向弧度值        |
| `angle` | number   | 可选；朝向角度值  |

### RequestPage

分页请求参数

#### 属性

| 名称       | 数据类型 | 说明       |
| ---------- | -------- | ---------- |
| `pageSize` | number   | 分页记录数 |
| `pageNum`  | number   | 分页页码   |

### RequestParam

请求参数

#### 属性

| 名称         | 数据类型                            | 说明                                               |
| ------------ | ----------------------------------- | -------------------------------------------------- |
| `robotId`    | string                              | 机器人标识                                         |
| `businessId` | string                              | 可选；业务标识                                     |
| `areaId`     | string                              | 可选；地图区域标识                                 |
| `type`       | number                              | 可选；POI 类型；参考：[POI Type](#/Define-PoiType) |
| `page`       | [RequestPage](#/Define-RequestPage) | 可选；结果分页参数                                 |
| `properties` | object                              | 可选；POI 过滤属性                                 |

### TaskInfo

任务信息

#### 属性

| 名称       | 数据类型                          | 说明                                                         |
| ---------- | --------------------------------- | ------------------------------------------------------------ |
| `name`     | string                            | 任务名称                                                     |
| `robotId`  | string                            | 机器人标识                                                   |
| `runNum`   | number                            | 任务执行次数<br/>默认为1；0 表示无限循环                     |
| `taskType` | number                            | 任务类型<br/>0 - 消杀<br/>1 - 回桩充电<br/>2 - 餐厅          |
| `runType`  | number                            | 运行类型<br/>0 - 定时消杀<br/>1 - 临时消杀<br/>20 - 快捷送餐<br/>21 - 多点送餐<br/>22 - 引领<br/>23 - 巡游<br/>24 - 返航<br/>25 - 充电桩 |
| `curPt`    | [TaskPoint](#/Define-TaskPoint)   | 机器人当前位置                                               |
| `taskPts`  | [TaskPoint](#/Define-TaskPoint)[] | 任务节点列表                                                 |
| `backPt`   | [TaskPoint](#/Define-TaskPoint)   | 可选；任务结束后返回的节点                                   |

### TaskPoint

任务节点信息

#### 属性

| 名称         | 数据类型                         | 说明                         |
| ------------ | -------------------------------- | ---------------------------- |
| `areaId`   | string                           | 任务节点所在地图区域标识     |
| `x`        | number                           | 任务节点坐标 x 分量          |
| `y`        | number                           | 任务节点坐标 y 分量          |
| `yaw`      | number                           | 任务节点朝向；单位：角度     |
| `type`     | number                           | POI 类型；参考 [POI Type](#/Define-PoiType) |
| `ext`      | object                           | 可选；任务节点自定义扩展信息 |
| `stepActs` | [BaseAction](#/Define-BaseAction)[] | 可选；任务节点动作列表       |

#### 示例

```json
{
  "x": 0.11,
  "y": 1.22,
  "yaw": 89,
  "areaId": "xxxx",
  "type": -1,
  "ext": {...},
  "stepActs": [...]
}
```

### FaultCode

底盘错误码

| 值 | 描述 |
| ----- | ----------- |
| 0 | 无效值 |
| 1001 | planning 节点未运行 |
| 1002 | occupancy_grid_server 节点未运行 |
| 1003 | map_server 节点未运行 |
| 1004 | cartographer_occupancy_grid_node 节点未运行 |
| 1005 | 超过1s没有避障图 /maps/5cm 消息 |
| 1006 | tracking_ctrl 节点未运行(已弃用) |
| 1007 | 运动过程中卡死 |
| 1008 | 运动中长时间没有明显缩短距离，可能卡死 |
| 2001 | wheel 节点未运行 |
| 2002 | 轮子过载 |
| 2003 | 左轮运行异常 |
| 2004 | 右轮运行异常 |
| 2005 | wheel_state 消息频率异常 |
| 2006 | 轮子驱动器报告的错误 |
| 2007 | 轮子失控报警 |
| 2008 | 轮子严重打滑 |
| 2009 | 轮控启动错误 |
| 2501 | 轮子打滑 |
| 3001 | odom 节点未运行 |
| 3002 | odom 消息频率异常 |
| 4001 | imu 节点未运行 |
| 4002 | imu 消息频率异常 |
| 4003 | imu 角速度异常(已弃用) |
| 4004 | 竖直角度异常,可能侧翻 |
| 4005 | imu 原地抖动 |
| 4006 | imu 原地自旋 |
| 4007 | imu 重连接 |
| 4008 | 倾斜角度极大，大概率已经摔倒 |
| 4501 | imu 未校准 |
| 5001 | lidar 节点未运行 |
| 5002 | lidar 消息频率异常 |
| 5003 | lidar 扫描频率持续异常，一般为超过1s |
| 5004 | lidar_perception_node 节点未运行 |
| 5005 | 向激光雷达发送指令异常 |
| 5501 | lidar 扫描频率短暂异常(已弃用) |
| 6003 | 存储空间严重不足 | 6001 | 1分钟内负载(load average)非常高 | 6002 | 10s内CPU平均使用率大于90% |
| 6004 | 核心温度高于阈值 |
| 6005 | 内存占用严重超过阈值 |
| 6006 | eMMC的磨损非常严重 |
| 6007 | 与头壳之间的网络中断 |
| 6008 | 重要系统文件配置错误 |
| 6009 | 磁盘写入量过高 |
| 6502 | 存储空间不足 | 6501 | 1分钟内负载(load average)高 |
| 6503 | 内存占用超过阈值 |
| 6505 | 开机启动时间同步失败(已弃用) | 6504 | 10s内CPU平均使用率大于80% |
| 6506 | 系统时间与互联网时间不一致 |
| 6507 | 开机启动脚本执行失败 |
| 6508 | eMMC的磨损严重 |
| 7001 | positioning 节点未运行 |
| 7002 | 定位质量不可靠 |
| 7003 | /slam/state 消息频率异常 |
| 7004 | 激光雷达判断定位质量不可靠 |
| 8001 | baseboard 节点未运行 |
| 8002 | battery_state 消息频率异常 |
| 8003 | 电量极低 |
| 8004 | 电池版故障 |
| 8005 | 充电弹片与电池反馈充电状态不一致 |
| 8006 | 电机电流超过阈值 |
| 8501 | 电量低 |
| 9001 | 充电桩/电梯门状态识别的 /detectors 节点未运行 |
| 9002 | bluetooth 节点未运行 |
| 9003 | 紧急停车按钮已按下 |
| 9004 | 切换到手动模式 |
| 9005 | 切换到远控模式 |
| 9006 | /sensor_manager_node 节点未运行 |
| 9007 | 底部传感器节点 /bottom_sensor_pack_node 未运行 |
| 9008 | /ax_platform_monitor 节点未运行 |
| 9009 | /monitor_watcher 节点未运行 |
| 9010 | 启动参数配置错误 |
| 9011 | 有程序崩溃 |
| 9012 | 光流频率异常 |
| 9013 | heatmap 节点未运行 |
| 9501 | 调试节点打开 |
| 9502 | ax-cache下存在.params.yaml, 该配置文件已弃用 |
| 9503 | 检测到光流硬件，但是没有配置使用 |
| 10001 | 对桩超过重试次数，未检测到touch信号 |
| 10002 | 充电底座未识别 |
| 10003 | 对桩超过重试次数，touch后长时间没有收到电流 |
| 11001 | camera_node 炬佑节点未运行 |
| 11002 | /depth_camera/forward 消息频率异常(已弃用) |
| 11003 | /depth_camera/downward 消息频率异常(已弃用) |
| 11004 | /depth_camera/forward 报告的错误(已弃用) |
| 11005 | /depth_camera/downward 报告的错误(已弃用) |
| 11006 | 无法找到深度摄像头硬件(已弃用) |
| 11007 | 炬佑深度摄像头上报的错误 |
| 11008 | 无法找到 RGB 摄像头硬件 |
| 11009 | /rgb_camera_node 节点未运行 |
| 11010 | RGB 摄像头其他错误 |
| 11011 | ihawk_node 节点未运行 |
| 11012 | ihawk 深度摄像头上报的错误 |
| 11013 | ihawk 深度摄像深度值异常，可能有遮挡(reserved) |
| 11501 | 深度相机没有校正 |

### StatisticsTotal

总统计数据信息

#### 属性

| 名称        | 数据类型 | 说明                                                                                                                             |
| ----------- | -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `startTime` | number   | 起始时间,单位：毫秒,以当天的 00:00:00 开始,最长时间为一个月                                                                      |
| `endTime`   | number   | 结束数据,单位：毫秒,以当天的 11:59:59 结束                                                                                       |
| `busIds`    | string[] | 非必填, 业务 id 集合                                                                                                             |
| `deviceIds` | string[] | 非必填, 机器人 sn 集合                                                                                                           |
| `dataItems` | string[] | 所需数据项, <br/>mileage - 总里程<br/>duration - 总时长<br/>taskMileage - 任务里程<br/> taskDuration - 任务时长<br/>chargingCount -  充电次数<br/> errCount - 底盘 error 次数<br/>locerrCount - 定位丢失次数<br/>warnCount - 警告次数<br/>dryBurnCount - 干烧次数<br/>obstructCount - 遇障次数<br/>taskCancelCount - 任务取消次数<br/>taskCount - 任务次数<br/>taskFinishCount - 任务完成次数<br/>taskPauseCount - 任务暂停次数<br/>disinfectCount - 消杀次数<br/>onSprayCount - 打开喷雾次数<br/>sprayMileage - 喷雾里程<br/>remoteCount - 远控次数<br/>low10BatCount - 电量低于 10%次数<br/>low20BatCount - 电量低于 20%次数<br/>emergencyCount - 急停次数<br/>gohomeCount - 回桩次数<br/>manualCount - 手动次数<br/>dispatchCount - 调度次数<br/>modspeedCount - 修改速度次数 |

#### 示例

```json
{
  "startTime": 1682870400000,
  "endTime": 1685548799000,
  "dataItems": ["taskDuration","taskMileage","mileage","duration","taskCount"]
}
```

### SingleTaskStatistics

单任务统计信息

#### 属性

| 名称     | 数据类型 | 说明                                                                                                                                                                                                             |
| -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `taskId` | string   | 任务 id                                                                                                                                                                                                          |
| `fields` | string[] | 所需数据项<br/>mileage - 里程<br/>cStartTime - 起始时间<br/>cEndTime - 结束时间<br/>disinfect - 消杀详情<br/>taskFinishCount - 任务完成次数<br/>taskPauseCount - 任务暂停次数<br/>taskCancelCount - 任务取消次数 |

#### 示例

```json
{
  "taskId": "322751f4-1c00-45c2-bcf3-0e42aa9fa2c4",
  "fields": [
    "cStartTime",
    "cEndTime",
    "mileage",
    "disinfect",
    "taskCancelCount",
    "errCount",
    "taskFinishCount",
    "taskPauseCount"
  ]
}
```

### TaskStatistics

任务统计信息

#### 属性

| 名称        | 数据类型 | 说明                                                        |
| ----------- | -------- | ----------------------------------------------------------- |
| `startTime` | number   | 起始时间,单位：毫秒,以当天的 00:00:00 开始,最长时间为一个月 |
| `endTime`   | number   | 结束数据,单位：毫秒,以当天的 11:59:59 结束                  |
| `type`      | number   | 任务类型<br/>0 - 消杀<br/>1 - 回桩<br/>2 - 配送<br/>3 - 召唤<br/>默认-1 全部       |

#### 示例

```json
{
  "startTime": 1682870400000,
  "endTime": 1685548799000,
  "type": -1
}
```





