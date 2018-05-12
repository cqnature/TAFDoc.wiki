TAF项目PVE系统设计
===
@(仕事中)[马克飞象, 设计, PVE, TAF]

[TOC]

## 1. 数据结构设计
### 1.1 用户数据设计
用户数据字段`pve`
```
{
    "chapterId": 1,    --当前章节id
    "stageId": 1,      --当前关卡id
    "passed": false    --当前关卡是否通过
}
```

### 1.2 配置设计
#### 1.2.1 PVE配置
`pve.json`
```
{
    "config": {
        "1" : {
            "chapterId": 1,              --章节
            "stage": {                   --关卡
                "1": {
                    "stageId": 1,         --关卡id
                    "passRewardId": 1,    --通关奖励
                    "productLines": [ 101, 102 ]    --idle奖励
                },
                ...
            }
        },
        ...
    }
}
```

#### 1.2.2 关卡配置
`pveStage.json`
暂定只有战斗队列信息，自动战斗逻辑还需要和策划确认。
```
{
    "config": {
        "1": {
            "id": 1,
            "battleTeam": {
                "foreman": {
                    "foremanId": 1,    --对应监工配置id
                    "grade": 1,        --对应的星级
                    "level": 1,        --对应的等级
                    "weaponId": 1,     --对应武器配置id 可以为0
                    "armorId": 0,      --对应防具配置id 可以为0
                    "prop": {          -- 道具的配置id 例子: {propId = 3},{},{}
                    }
                }
            }
        },
        ...
    }
}
```

### 1.3 其他配置关联修改
#### 1.3.1 解锁配置
`unlockSystem.json`，增加pve解锁字段
```
{
    "config": {
        ...
        "pve": {
            "unlockId": 101
        },
        ...
    }
}
```

#### 1.3.2 生产线配置
生产线用户数据中增加pve类型的生产线
```
{
    "1": {
        "id" : 1,                       --生产线实例id
        "configId" : 1,                 --生产线配置id
        "mantoId" : 1,                  --生产线所在矿层id
        "settleTime" : 15012134,        --生产线上次结算时间戳
        "current" : 10,                 --生产线当前结算个数
        "speed" : 1,                    --生产线生产速度
        "effectTime" : 15012133,        --生产线持续时间戳
        "activated" : true,             --是否激活
        "type" : 0,                     --生产线类型 0-普通 1-道具 2-监工 3-广告buff 4-pve
        "foreignId" : 0                 --生产线外键id 
    }
}
```

## 2. 服务器接口设计

### 2.1 Battle.pveEnd

#### 2.1.1 接口名称
pve战斗结束
战斗胜利的情况下会变更生产线，这里需要先停掉之前的生产线。然后创建新的生产线。

#### 2.1.2 输入参数
```
{
    "userId": 1,      -- 用户id
    "chapterId": 1,   --章节id
    "stageId": 1,     --关卡id
    "fightResult": "[1,2,3]", -- 结果 1->失败，2->平局，3->胜利
    -- userBattle 用户的队伍信息，道具携带和replay
    "userBattle": "{\"battleTeam\":{\"foreman\":[{\"foremanId\":1,\"foremanInstanceId\":1},{\"foremanId\":2,\"foremanInstanceId\":2},{\"foremanId\":3,\"foremanInstanceId\":3}],\"prop\":[1,2]},\"replay\":\"saszxasaaskid\"}",
    "usedProp": "[1,2]" -- 使用道具情况
}
```
#### 2.1.3 输出参数
```
{
    "changeObject": {
        --奖励发放后的物品变化，武器衣服道具的变化
        --通关后生产线的变化
        --pve数据变化
        --银箱子变化，金箱子变化
        --战斗队列变化
    },
    "slot": {
        "id": 4,
        "configId": 4,
        "chestLevel": 1,
        "unlockTime": 0,
        "isViewAd": false,
        "isInviteFb": false,
        "isVipEffect": false
    }
}
```

### 2.2 Battle.collect

#### 2.2.1 接口名称
收集pve挂机奖励

#### 2.2.2 输入参数
```
无
```

#### 2.2.3 输出参数
```
{
    "changeObject": {
        --金币和经验蛋变化
        --生产线变化
    }
}
```