TAF矿层广告系统设计
===

[TOC]

## 1. 数据结构设计

### 1.1 矿层广告用户数据
```
{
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
        "spinMantoReward": {
            "pools": {      --抽取奖励池
                "1": {      --用户等级
                    "level":  1,
                    "config":  {
                        "1": {      --奖励id
                            "rewardId": 1,
                            "weight": 10      --抽取权重
                        },
                        ...
                    }
                },
                ...
            },
            "triggerLimit": 5,   --矿层广告触发次数上限
            "disappearTime": 600,   --矿层广告出现后消失时间
            "appearInterval Time": 600,   --矿层广告触发间隔时间
        },
        ...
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
