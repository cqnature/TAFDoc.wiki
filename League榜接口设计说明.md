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