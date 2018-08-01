TAF订单系统设计
===


[TOC]

## 1. 数据结构设计

### 1.1 用户数据

```
    {
        "main": {
            "1": {
                "id": 1,
                "unlocked": false,
                "tradePoolId": 0,
            },
            ...
        },
        "superTradeMultiple": 1,      --超级订单奖励倍数
        "superTradeEndTime": 0,      --超级订单完成截止时间
        "sectionId": 1,     --阶段id
        "groupSequenceId": 1     --订单组序列id
        "currentGroupId": 1     --当前正在做订单组id
        "refreshSectionTime": 0     --订单阶段刷新时间, 0代表不需要刷新
        "section": {     --阶段全部订单组
            "1": {     --订单组id,完成整组订单后删除
                "id": 1，
                "tradeGroup": {     --订单组全部订单池，填充到订单槽后立即删除
                    "1": {     --订单池id
                        "id": 1，
                        "list": [     --订单内容
                            {
                                "key": "ore1",     --订单要求物品, objectKey
                                "count": 10     --订单要求数量
                            }
                        ]
                    },
                    ...
                }
            }
            ...
        }
    }
```

### 1.2 订单配置

```
{
    "initData" : {     --初始化数据

    },
    "config": {
        "common": {     --通用配置
            "unitRewardId": {     --订单object对应单个奖励Id  objectKey -> rewardId
                "ore1": 1,
                "complex1": 2,
                ...
            },
            "unitSectionGroupCount": 10,     --单个阶段订单组数
            "unitGroupTradeCount": 8,     --单个订单组订单数
            "setctionFinishCd": 1     --阶段完成冷却时间
            "groupType": {     --订单组类型
                "1": {     --订单组类型id
                    "id": 1,
                    "complexLevel": [0],     --订单组要求合成物类型, 0代表为纯矿石,对应到合成物等级
                    "randSupplyCount": 2,     --随机填充次数
                },
                ...
            }
        },
        "section": {     --阶段配置
            "1": {
                "id": 1     --阶段id
                "setctionFinishRewardId": 1     --阶段完成奖励id
                "onMantoCowboyGrade": 8,     --矿层牛仔总星级数
                "onMantoCowboyLevel": 20,     --矿层牛仔总等级数
                "superTradeIntervalCount": -1,     --超级订单出现间隔订单组数, -1 代表不出现超级订单组
                "superTradeDuration": 600,     --超级订单持续时间
                "superTradeMultiple": 1,     --超级订单倍数
                "oreTotalCount": 1000,     --矿石总数量
                "complexTotalCount": {     --各级合成物总数量 complexLevel -> count
                    "1": 100,
                    "2": 20,
                    "3": 0
                },
                "oreRewaradModulus": 0.8,     --矿石获得系数
                "complexRewaradModulus": 0.8,     --合成物获得系数
                "groupSequence": {     --订单组序列
                    "1": {     --订单组序列id
                        "id": 1,
                        "groupTypeId": 1     --对应common配置中订单组类型id
                    },
                    ...
                }
            },
            ...
        }
    }
}
```

## 2. 接口设计
