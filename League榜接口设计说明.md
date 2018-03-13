### League榜模块

### 1.1 League.getRankInfo

#### 1.1.1 接口名称
获取League榜信息

#### 1.1.2 输入参数
```
{
    "userId": 1       --用户id
}
```

#### 1.1.3 输出参数
```
{
    "endTime": 21514,       --总榜结算时间
    "rankInfo": [
        {
            "userId": 11,       --用户Id
            "userAvatar": 0,       --用户头像
            "userName": "AAA",       --用户名
            "userLevel": 1,       --用户等级
            "isVip": true,       --是否Vip
            "winFromUserId": [1,2,3]       --战胜过的用户id
        }
    ]
}
```

### 1.2 League.battleBegin

#### 1.2.1 接口名称
League榜战斗开始

#### 1.2.2 输入参数
```
{
    "userId": 1,       --用户id
    "enemyId": 1       --对手id
}
```

#### 1.2.3 输出参数
```
{
    "replayData": {       --对手Replay数据
    },
    "changeObject": {
    }
}
```

### 1.3 League.battleEnd

#### 1.3.1 接口名称
League榜战后

### 1.3.2 输入参数
```
{
    "userId": 1       --用户id
}
```

#### 1.3.3 输出参数
```
{
    "slot": {       --发放箱子对应槽位Id信息
    },
    "changeObject": {
    }
}

```