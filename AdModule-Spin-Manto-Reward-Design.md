TAF矿层广告系统设计
===
@(仕事中)[马克飞象, 设计, 广告, 矿层广告]

[TOC]

## 1. 数据结构设计
模块名：`adModule`

### 1.1 矿层广告用户数据
```
{
    "speedGoldLineAd": {
        "cooldown": 15003244523，
        "startTime": 15003242523,
        "endTime": 15003244523
    },
    "upgradeCowboyAd": {
        "1" : {
            "cooldown": 15003244523
        },
        ...
    }
}
```

### 1.2 矿层广告redis数据
```
{
    "redisData": {
        "adModule": {
            "spinMantoRewardCount": 1     --已观看次数
        },
        ...
    }
}
```

### 1.3 矿层广告配置
```
{
    "config": {
        "adRewards": {},
        "spinMantoReward": {},
        "speedGoldLineAd": {
            "cooldown": 28800,
            "effectTime": 60,
            "speed": 5
        },
        "upgradeCowboyAd": {
            "1": {
                "defaultGrade": 1,
                "upgradeGrade": 2,
                "upgradeLevel": 1,
                "cooldown": 28800
            }
        }
    }
}
```

## 2.接口设计
### 2.1 AdModule.spinMantoReward

#### 2.1.1 接口名称
抽取矿层广告奖励

#### 2.1.2 输入参数
```
{

}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
    }
}
```

### 2.2 AdModule.speedGoldLine

#### 2.2.1 接口名称
观看矿层加速金币产量广告

#### 2.2.2 输入参数
```
{

}
```

#### 2.2.3 输出参数
```
{
    "changeObject": {
	    "productLine": {
	    },
	    "adModule": {
	    }
    }
}
```

### 2.3 AdModule.upgradeCowboy

#### 2.3.1 接口名称
观看获取牛仔后升级牛仔广告

#### 2.3.2 输入参数
```
{
	"foremanId": 1
}
```

#### 2.3.3 输出参数
```
{
    "changeObject": {
	    "foreman": {
	    },
	    "adModule": {
	    }
    }
}
```
