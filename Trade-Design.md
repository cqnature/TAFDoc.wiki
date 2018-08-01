TAF订单系统设计
===


## 1. 数据结构设计

### 1.1 用户数据

```
{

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
