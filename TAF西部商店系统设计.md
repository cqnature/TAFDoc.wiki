TAF西部商店系统设计
===
@(仕事中)[马克飞象, 设计, 商店, 西部商店]

[TOC]

## 1. 数据结构设计

### 1.1 用户数据
```
{
    "main": {
        "1": {            
            "id": 1,             --商店槽位id
            "unlocked": false,     --是否解锁，不同于解锁系统的自动解锁，是手动触发的解锁，就不通过解锁系统管理，无论是否解锁都需要填充商品
            "bought": false,       --是否购买，刷新商店的时候重置为false
            "createUserLevel": 1,  --筛选时的用户等级
            "objectId": 1,         --物品id，对应池子
            "instanceData": {      --商品的实例数据，比如武器和防具就有，没有的情况下该字段不存在，购买成功后该数据需要传给对应的模块做增加物品逻辑，需要确认实例是否可能有多个，有多个要改成数组。
                "configId": 1,
                "level": 1,          --当前等级
                "skillId":  1,       --技能id，从技能池中选择
                "mainPropertyId": 1,   --主属性id
                "mainRan": 0.8,        --主属性随机值
                "subPropertyId": 1,    --特殊属性id
                "subRan": 0.9          --特殊属性随机值
            }
        },
        ...
    },
    "refreshTime": 15000232423,    --刷新时间
    "refreshSiftPoolLevel": 1    --刷新时对应的配置等级，对应 siftPool 的 userLevel
}
```

### 1.2 槽位配置
```
{
    "initData": {
        "main": {
            "1": {
                "id": 1,
                "unlocked": false,
                "bought": false,
                "objectId": 0,
                "instanceData": {
                }
            },
            ...
        },
        "refreshTime": 0,      --0表示初始化值，还未刷新商店
        "refreshSiftPoolLevel": 1    --刷新时的用户等级
    },
    "config": {
        "intervalTime": 3600,    --刷新间隔时间, 秒
        "1": {
            "id": 1,          --槽位id
            "unlockCostId": 1001      --解锁槽位消耗资源id
        },
        ...
    },
    "siftPool": {       --筛选池子
        "1": {
            "userLevel": 1,
            "slots": {
                "1": {
                    "slotId": 1,      --槽位id
                    "objects": {
                        "1": {
                            "objectId": 1,
                            "rewardId": 1,  --填充的物品和物品个数
                            "costId": 1,    --消耗的资源
                            "weight": 100   --随机的权重
                        },
                        ...
                    }
                },
                ...
            }
        }
        ...
    }
}
```

## 2.接口设计
### 2.1 WestShop.unlockSlot

#### 2.1.1 接口名称
西部商店解锁槽位

#### 2.1.2 输入参数
```
{
    "slotId": 1       --槽位id
}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
        "resource": {
            
        },
        "westShop": {
            "main": {
                "1": {
                    "unlocked": true     --已解锁标志位
                }
            }
        }
    }
}
```

### 2.2 WestShop.refresh

#### 2.2.1 接口名称
西部商店刷新

#### 2.2.2 输入参数
```
{
    无
}
```

#### 2.2.3 输出参数
```
{
    "changeObject": {
        "westShop": {
            
        }
    }
}
```