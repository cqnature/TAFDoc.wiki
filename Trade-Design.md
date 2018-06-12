订单设计
===

[COKE TSANG]

## 1. 数据结构设计

### 1.1 用户数据
```
{
    
}
```

### 1.2 配置
```
{
    "initData": {
        "main": {
            "1": {    --订单id
                "id": 1,
                "unlocked": false,
                "cooldowning": false,
                "cooldown": 0,
                "configId": 0,
                "createLevel": 1,
                "superTradeMultiple": 1,
                "superTradeEndTime": 0
            }
        },
        "exchangeGroup": {
            "refreshTime": 15343544,
            "configId": 1,
            "remainTradeId": [2, 3]
        },
        "group": {
            "configId": 1,
            "remainTradeId": [4, 5]
        }
    },
    "config": {
        "group": {
            "1": {
                "level": 1,
                "10": {
                       "precent": 10
                       "groupId": {
                        "1": [
                            1, 
                            2
                        ],
                        "2": [
                            3, 
                            4
                        ]
                    }
                }
            }
        },
        "pools": {
            "1": {
                "level": 1,
                "1": {
                    "configId": 1,
                    "rewardId": 2001,
                    "superTradeMultiple": 1,
                    "superTradeDuration": 0,
                    "list": [
                        {
                            "key": "ore1",
                            "count": 2
                        }
                    ]
                }
            }
        },
        "exchangePools": {
            "1": {
                "level": 1,
                "1": {
                    "configId": 1,
                    "rewardId": 2001,
                    "superTradeMultiple": 1,
                    "superTradeDuration": 0,
                    "list": [
                        {
                            "key": "ore1",
                            "count": 2
                        }
                    ]
                }
            }
        }
    }
}
```
