TAF订单系统设计
===

## 1. 数据结构设计

### 1.1 用户数据

```
    {
        "main": {
            "1": {
                "id": 1,
                "tradeConfigId": 0,
                "list": []
            },
            ...
        },
        "superTradeEndTime": 0,      --超级订单完成截止时间
        "currentSectionId": 1,     --当前阶段id
        "currentSetId": 1,     --当前组集id
        "currentGroupId": 1,     --当前订单组id
        "currentGroupFinishCount": 0,     --当前订单组完成次数，随组集刷新一起刷新为0
        "refreshSetTime": 0     --组集刷新时间, 0代表不需要刷新
        "refreshSetCount": 0     --组集刷新次数，不刷新，永久累计
        "tradeGroup": {     --订单组全部订单，填充到订单槽后立即删除
            "1": {     --订单id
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
```

### 1.2 订单配置

```
{
    "initData" : {     --初始化数据

    },
    "config": {
        "common": {     --通用配置
            "unitGroupTradeCount": 8,     --单个订单组订单数
            "setFinishCd": {     --组集完成冷却时间,刷新组集次数 -> 刷新秒数  取大于当前次数的冷却时间，例如 刷新1次取的是100，3次以后都是600
                "0": 100,
                "3": 600
            },
            "unitTradeRewardId": {     --单个订单object对应单位奖励Id  objectKey -> rewardId
                "ore1": 1,
                "complex1": 2,
                ...
            },
            "groupType": {     --订单组类型
                "1": {     --订单组类型id
                    "id": 1,
                    "baseComplexLevel": 0,     --订单组基础合成物类型, 0代表为纯矿石,对应合成物等级
                    "requireComplexLevel": 1,     --订单组要求合成物类型, 0代表为纯矿石,对应合成物等级
                    "randSupplyCount": 2,     --随机填充次数
                },
                ...
            },
            "mantoOreProduct": {     --矿层id对应生产矿石id  mantoId -> oreId
                "1": 1,
                "2": 1,
                "3": 2,
                ...
            }
        },
        "section": {     --阶段配置
            "1": {
                "id": 1     --阶段id
                "onMantoCowboyGrade": 8,     --矿层牛仔总星级数
                "onMantoCowboyLevel": 20,     --矿层牛仔总等级数
                "oreRewaradModulus": 0.8,     --矿石获得系数
                "complexRewaradModulus": 0.8,     --合成物获得系数
                "set": {     --组集id
                    "1": {
                        "id": 1     --组集id
                        "finishRewardId": 1     --组集完成奖励id
                        "superTradeIntervalCount": -1,     --超级订单出现间隔订单组数, -1 代表不出现超级订单组
                        "superTradeDuration": 600,     --超级订单持续时间
                        "superTradeMultiple": 1,     --超级订单倍数
                        "oreTotalCount": 1000,     --矿石总数量
                        "complexTotalCount": {     --各级合成物总数量 complexLevel -> count
                            "1": 100,
                            "2": 20,
                            "3": 0
                        },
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
            },
            ...
        }
    }
}
```

## 2. 接口设计
