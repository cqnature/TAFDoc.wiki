#TD项目每日登陆奖励系统设计
 
 
## 1. 数据结构设计
### 1.1 用户数据设计
用户数据字段`checkInReward`
```
{
    "sequence": { -- 序列循环数据
        "sequenceId": 1,
        "sequenceIndex": 0
    },
    "checkInTime": 0, -- 签到时间
    "checkIn": false  -- 是否已签到
}
```

### 1.2 配置设计
#### 1.2.1 PVE配置
`checkInReward.json`
```
{
    "initData": {
        "sequence": { -- 序列循环数据
            "sequenceId": 1,
            "sequenceIndex": 0
        },
        "checkInTime": 0, -- 签到时间
        "checkIn": false  -- 是否已签到
    },
    "config": {
        "sequence": {
            "start": 1,
            "end": 1,
            "loopStart": 1,
            "loopEnd": 1,
            "list": {
                "1": [
                    1,
                    2,
                    3
                ]
            }
        }
    }
}
```

### 1.3 其他配置关联修改
#### 1.3.1 解锁配置
`unlockSystem.json`，增加dailyReward解锁字段
```
{
    "config": {
        ...
        "checkInReward": {
            "unlockId": 101
        },
        ...
    }
}
```

## 2. 服务器接口设计

### 2.1 CheckInReward.checkIn

#### 2.1.1 接口名称
每日签到
每天登陆签到接口，并且获得对应的签到奖励

#### 2.1.2 输入参数
```
{
    "userId": 1,      -- 用户id
}
```
#### 2.1.3 输出参数
```
{
    "changeObject": {
        --奖励发放后的物品变化，武器衣服道具的变化
    }
}
```

## 3. UI流程图
![liuchengtu](http://wx3.sinaimg.cn/mw690/0060lm7Tly1frj0sze8pjj30q20kmq42.jpg)

## 4. 具体判断逻辑
```
bool canCheckIn = false;
bool unlock = 解锁系统获得结果
if (unlock) {
	canCheckIn = true;
}
bool curCheckInTime = 根据checkInTime，获取第2天的时间，
例如签到的时间是 早上2018-05-21-08:30:30，
那么就获取2018-05-22-00:00:00的时间

if (curCheckInTime <= 当前时间 && passed) {
	canCheckIn = true;
} else if (!passed) {
	canCheckIn = true;
} else {
	canCheckIn = false;
}

```