### 在机器人屏幕上配置Mqtt服务地址
机器人设置->机器人功能->呼叫功能->本地微服务。打开并设置主机IP地址（主机地址就是mosquitto所在的设备的IP地址）

### 主题配置
#### 上位机发送主题
/a1ZNnqHo7Cu/70756475313335/user/sub_sdk
#### 上位机订阅主题
/a1ZNnqHo7Cu/70756475313335/user/pub_sdk

### 机器人广播数据
##### 实时位置数据
```
{
    "body": {
        "angle": 0.17246865438728823, //机器人的角度
        "x": 0.44889391421685226, //机器人的坐标 X
        "y": -0.0364222833394097  //机器人的坐标 y
    },
    "groupId": "default",
    "from": "",
    "msgId": "yl5tro2x",
    "msgType": "notifyRobotPose", //位置的字段
    "source": "70756475313335",
    "sourceType": "",
    "target": "any"
}
```
##### 实时任务数据
```
{
    "body": {
        "destination": {
            "name": "5-T4电话间",
            "type": "Table"
        },
        "robotGoState": "Arriving",
        "role": "sdk"
    },
    "groupId": "default",
    "from": "",
    "msgId": "2sx4h541",
    "msgType": "notifyGoState",
    "source": "70756475313335",
    "sourceType": "",
    "target": "taskStatus"  /任务状态
}

说明：robotGoState ： 1.Cancel 取消任务  2.Arriving：任务执行中  3.Arrived：达到目的地 
4.Complete ：任务完成  5.Error ：中间发生错误
```

### 下发坐标导航任务
##### 发送数据
```
{
    "msgId": "jWfxTmPm",
    "msgType": "/move/any",
    "source": "master",
    "vn": "1.3.3",
    "vc": 0,
    "body": {
        "x": -0.41, //根据实际位置坐标下发
        "y": 1.08, 
        "z": 2.93
    },
    "target": "70756475313335"
}
```
##### 机器人返回
```
{
    "body": {
        "success": true // true代表成功  false代表的是失败
    },
    "from": "",
    "msgId": "4b3e09c6-b73f-41b2-b014-fbc06bce2e74",
    "msgType": "/move/any",
    "source": "90037142992d",
    "sourceType": "",
    "target": "master"
}
```
### 取消坐标导航任务

##### 发送数据
```
{
    "msgId": "jWfxTmPm",
    "msgType": "/move/cancelAny",
    "source": "master",
    "body": null,
    "target": "90037142992d"
}
```
##### 机器人返回
```
{
  "body": {
    "success": true
  },
  "from": "",
  "msgId": "b6619f72-5aec-4fb3-b2db-3924b803da0c",
  "msgType": "/move/cancelAny",
  "source": "70756475313335",
  "sourceType": "",
  "target": "master"
}
```
### 下发点位导航任务
##### 发送数据
```
{
    "msgId": "jWfxTmPm",
    "msgType": "/move/dest", //消息的类型
    "source": "master",
    "vn": "1.3.3",
    "vc": 0,
    "body": "雪珍",//地图上面的点位的名称（根据实际点位名称传）
    "target": "70756475313335"
}
```
##### 机器人返回
```
{
    "body": {
        "success": true // true代表成功  false代表的是失败
    },
    "from": "",
    "msgId": "4b3e09c6-b73f-41b2-b014-fbc06bce2e74",
    "msgType": "/move/dest",
    "source": "90037142992d",
    "sourceType": "",
    "target": "master"
}
```
### 取消点位导航任务
##### 发送数据
```
{
    "msgId": "jWfxTmPm",
    "msgType": "cancelCall", //取消目标点
    "source": "OpenPlatform",
    "groupId": null,
    "body": {
        "destination": {
            "name": "雪珍",
            "type": "table"
        }
    },
    "target": "70756475313335"
}
```
##### 机器人返回
```
{
    "body": {
        "success": true // true代表成功  false代表的是失败
    },
    "from": "",
    "msgId": "4b3e09c6-b73f-41b2-b014-fbc06bce2e74",
    "msgType": "/move/dest",
    "source": "90037142992d",
    "sourceType": "",
    "target": "master"
}
```

### 下发充电任务
##### 发送数据
```
{
    "msgId": "jWfxTmPm",
    "msgType": "/move/charge", //类型
    "source": "master",
    "body": null,
    "target": "70756475313335"
}
```
##### 机器人返回
```
{
    "body": {
        "success": true // true代表成功  false代表的是失败
    },
    "from": "",
    "msgId": "4b3e09c6-b73f-41b2-b014-fbc06bce2e74",
    "msgType": "/move/charge",
    "source": "90037142992d",
    "sourceType": "",
    "target": "master"
}
```
### 取消充电任务
##### 发送数据
```
{
    "msgId": "jWfxTmPm",
    "msgType": "/move/cancelCharge", //类型
    "source": "master",
    "body": null,
    "target": "70756475313335"
}
```
##### 机器人返回
```
{
  "body": {
    "success": true
  },
  "from": "",
  "msgId": "053198df-9615-4e05-90a3-02e1106b7709",
  "msgType": "/move/cancelCharge",
  "source": "70756475313335",
  "sourceType": "",
  "target": "master"
}
```