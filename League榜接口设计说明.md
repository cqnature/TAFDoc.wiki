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
    "startTime": 21514,       --段位榜赛季开始时间
    "endTime": 21514,       --段位榜赛季结算时间
    "settling": false,       --段位榜是否结算中
    "settleStartTime": 21514,       --段位榜结算开始时间
    "settleEndTime": 21514,       --段位榜结算结束时间
    "rankInfo": [
        {
            "userId": 11,       --用户Id
            "leagueConfigId": 1,       --当前段位Id
            "userAvatar": 0,       --用户头像
            "userName": "AAA",       --用户名
            "userLevel": 1,       --用户等级
            "isVip": true,       --是否Vip
            "winFromUserId": [1,2,3]       --战胜过的用户id
        }
    ],
    "userInfo": {
            "userId": 11,       --用户Id
            "leagueConfigId": 1,       --当前段位Id
            "userAvatar": 0,       --用户头像
            "userName": "AAA",       --用户名
            "userLevel": 1,       --用户等级
            "isVip": true,       --是否Vip
            "winFromUserId": [1,2,3]       --战胜过的用户id
    }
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
### 1.4 League.getDefenseLog

#### 1.4.1 接口名称
获取League榜复仇记录

#### 1.4.2 输入参数
```
{
    "userId": 1,       --用户id
}
```

#### 1.4.3 输出参数
```
[
    {
        "id" => 1,       --防守记录id
        "time" => 3256436,       --防守时间
        "enemyId" => 1,       --防守记录对手id
        "victory" => true,       --防守是否胜利
        "revenge" => false,       --是否可以复仇
        "userName": "AAAA",       --用户名
        "isVip": true,       --是否Vip
        "userAvatar": 1,       --用户头像
        "userLevel": 1111,       --用户等级
        "isNew": true,       --是否新记录
    }
]

```
### 1.5 League.updateDefenseLogStatus

#### 1.5.1 接口名称
更新总榜复仇记录状态信息

### 1.5.2 输入参数
```
{
    "userId": 1,       --用户id
    "logIdList": [1,2,3],       --防守记录id
}
```

#### 1.5.3 输出参数
```
{
    "changeObject": {
    }
}

```
### 1.6 League.revenge

#### 1.6.1 接口名称
总榜复仇

#### 1.6.2 输入参数
```
{
    "userId": 1,       --用户id
    "logId": 1,       --复仇记录id
    "enemyId": 1       --对手id
}
```

#### 1.6.3 输出参数
```
{
    "replayData": {       --对手Replay数据
    },
    "changeObject": {
    }
}

```
### 1.7 

#### 1.7.1 接口名称
登录返回段位榜数据结构

#### 1.7.2 输入参数
```
{
    "userId": 1,       --用户id
}
```

#### 1.7.3 输出参数
```
{
    "league": [       --段位榜登录返回信息
        {
               "status":true,        --上赛季是否结算
               "lastLeagueConfigId":1,       --上赛季leagueConfigId
               "currentLeagueConfigId":1,       --当前赛季leagueConfigId
               "startTime": 21514,       --段位榜赛季开始时间
               "endTime": 21514,       --段位榜赛季结算时间
               "settling": false,       --段位榜是否结算中
               "settleStartTime": 21514,       --段位榜结算开始时间
               "settleEndTime": 21514,       --段位榜结算结束时间
        }
    ]
}
```