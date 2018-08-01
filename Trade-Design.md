TAF订单系统设计
===
@(仕事中)[马克飞象, 设计, 订单]

[TOC]

## 1. 数据结构设计

### 1.1 用户数据

```
{
    "main": {
        "1": {
            "id": 1,
            "unlocked": false,
            "superTradeEndTime": 0,
            "tradeId": 0
        },
        ...
        "101": {
            "id": 1,
            "unlocked": false,
            "superTradeEndTime": 0,
            "tradeId": 0
        },
        ...
    },
    "orderGroup": {
        "nextRefreshTime": 0,            --下一订单组集合刷新时间
        "sectionId": 0,
        "setId": 0,
        "groupId": 0,
        "remainTradeId": []
    },
    "exchangeGroup": {
        "refreshTime": 0,
        "nextRefreshTime": 0,
        "sectionId": 0,
        "setId": 0,
        "groupId": 0,
        "remainTradeId": []
    },
    "triggerNextSection": false,     --是否触发下一分段
    "refreshTradeSetCount": 0,       --刷新普通订单组集合个数
    "refreshExchangeSetCount": 0,    --刷新exchange订单组集合个数
    "refreshTradeGroupCount": 0,
    "refreshFoodTradeGroupCount": 0,
    "completeFoodTradeCount": 0,
    "completeFoodSuperTradeCount": 0
}
```

### 1.2 订单配置

```
{
    "initData" : {                   --初始化数据
        {
            "main": {
                "1": {               --普通订单槽位
                    "id": 1,
                    "unlocked": false,
                    "superTradeEndTime": 0,
                    "tradeId": 0
                },
                ...
                "101": {             --exchange订单槽位
                    "id": 1,
                    "unlocked": false,
                    "superTradeEndTime": 0,
                    "tradeId": 0
                },
                ...
            },
            "orderGroup": {
                "nextRefreshTime": 0,            --下一订单组集合刷新时间
                "sectionId": 0,
                "setId": 0,
                "groupId": 0,
                "triggerNextSection": false,     --是否触发下一分段
                "remainTradeId": []
            },
            "exchangeGroup": {
                "refreshTime": 0,
                "nextRefreshTime": 0,
                "sectionId": 0,
                "setId": 0,
                "groupId": 0,
                "remainTradeId": []
            },
            "triggerNextSection": false,     --是否触发下一分段
            "refreshTradeSetCount": 0,       --刷新普通订单组集合个数
            "refreshExchangeSetCount": 0,    --刷新exchange订单组集合个数
            "refreshTradeGroupCount": 0,
            "refreshFoodTradeGroupCount": 0,
            "completeFoodTradeCount": 0,
            "completeFoodSuperTradeCount": 0
        }
    },
    "refreshOrderTradeLimitLevel": 3,      --
    "config": {
        "1": {
            "id": 1,                  --槽位id
            "type": "trade"           --trade-普通订单,exchange-exchange订单
        },
        ...
    },
    "setRefreshConfig": {
        "trade": {
            "prepare": [0, 100, 300],
            "intervalTime": 14400
        },
        "exchange": {
            "prepare": [0, 100, 300],
            "intervalTime": 14400
        }
    },
    "requireSections": {
        "1": {
            "sectionId": 1,
            "nextRequire": {
                "grade": 10,
                "level": 100
            },
            "order": {
                "sets": {
                    "1": {
                        "setId": 1,
                        "groups": {
                            "1": {
                                "groupId": 1
                                "tradeIds": {
                                    "1": {
                                        "tradeId": 1,
                                        "rewardId": 3000001,
                                        "superTradeMultiple": 1,
                                        "superTradeDuration": 0,
                                        "list": [
                                            {
                                                "key": "ore1",
                                                "count": "2"
                                            },
                                            ...
                                        ]
                                    },
                                    ...
                                },
                            },
                            ...
                        }
                        "setRewardId": 1
                    },
                    ...
                }
            },
            "exchange": {
                "sets": {
                    "1": {
                        "setId": 1,
                        "groups": {
                            "1": {
                                "groupId": 1
                                "tradeIds": {
                                    "1": {
                                        "tradeId": 1,
                                        "rewardId": 3000001,
                                        "superTradeMultiple": 1,
                                        "superTradeDuration": 0,
                                        "list": [
                                            {
                                                "key": "ore1",
                                                "count": "2"
                                            },
                                            ...
                                        ]
                                    },
                                    ...
                                },
                            },
                            ...
                        }
                    },
                    ...
                }
            }
        }
    }
}
```

## 2. 接口设计

订单没有新接口
order订单组集合中的所有订单组完成后，则获得订单组集合奖励
exchange订单组集合完成没有奖励