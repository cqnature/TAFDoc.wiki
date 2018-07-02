#VIP系统设计

## 1. 数据结构设计
### 1.1 用户数据设计
用户数据字段 `vip`
```
{
    "main": {
        "1": {  -- VIP月卡数据
            "vipId": 1,
            "expireTime": 1520501006
        },
        "2": {  -- VIP积分数据
            "vipId": 2,
            "payCount": 1520  -- 累计付费美元数，取iap配置价格相加
        }
    }
}
```

### 1.2 配置设计
#### 1.2.1 vip配置
`vip.json`
```
{
    "initData": {
        "main": {
            "1": {  -- VIP月卡数据
                "vipId": 1,
                "expireTime": 1520501006
            },
            "2": {  -- VIP积分数据
                "vipId": 2,
                "payCount": 1520  -- 累计付费美元数，取iap配置价格相加
            }
        }
    },
    "config": {
        "1": {  -- VIP月卡配置
            "vipId": 1,
            "productId": 1,
            "dailyRewardId": 401,
            "duration": 2592000,
            "multiplier": 2
        },
        "2": {  -- VIP积分配置
            "vipId": 2,
            "unitScore": 50,  -- 1美元对应积分数，vip积分=累计付费美元数*单位积分数
            "scoreLevel": {  -- 积分对应vip等级
                "0": {  -- vip等级
                    "level": 0,
                    "score": 0  -- 所需最低积分
                },
                "1": {  -- vip等级
                    "level": 1,
                    "rewardId": 1,  -- 达到等级时发放一次性奖励id
                    "score": 50  -- 所需最低积分
                }
            }
        }
    },
    "privilegeConfig": {  -- 特权配置，根据用户的vip等级遍历levelConfig中是否存在此等级配置判断是否拥有此项特权
        "1": {  -- 跳过广告特权
            "id": 1,  -- 特权id
            "levelConfig": {  -- vip等级对应次数
                "1":{  -- vip等级
                    "vipLevel": 1,
                    "count": 2
                },
                .......
            }
        },
        "2": {  -- 免费加速合成物特权
            "id": 2,  -- 特权id
            "levelConfig": {  -- vip等级对应次数
                "2":{  -- vip等级
                    "vipLevel": 2,
                    "rewardId": 1
                },
                .......
            }
        },
        "3": {  -- 增加exchange订单获得特权
            "id": 3,  -- 特权id
            "levelConfig": {  -- vip等级对应加成百分比
                "1":{  -- vip等级
                    "vipLevel": 1,
                    "modulus": 10  -- 加成百分比，计算时取 1+配置系数/100 计算获得总数
                },
                .......
            }
        },
    }
}
```


## 2. 服务器接口设计

### 2.1 

#### 2.1.1 接口名称

#### 2.1.2 输入参数
```
{
    "userId": 1,      -- 用户id
}
```
#### 2.1.3 输出参数
```

```