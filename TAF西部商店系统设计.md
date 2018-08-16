TAF西部商店系统设计
===
@(仕事中)[马克飞象, 设计, 西部商店]

[TOC]

## 1. 数据结构设计
模块名： `westShop`

### 1.1 用户数据
数据库数据

```
{
    "main": {
        "1": {
            "id": 1,
            "unlocked": true,
            "bought": true,
            "backupObjectId": 0    --备选池子物品id， 0-表示使用不是备选池的商品
        },
        ...
    },
    "refreshTime": 0,
    "refreshCount": 0,
    "groupId": 1,
    "setId": 1
}
```

redis数据

```
{
    "groups": {
        "1": {
            "objects": {
                "1" {
                    "id": 1,         --商品id
                    "buyCount": 3
                }
            }
        }
    }
}
```

### 1.2 订单配置
`westShop.json`

```
{
    "initData" : {      --初始化数据
        "main": {
            "1": {
                "id": 1,
                "unlocked": true,
                "bought": true,
                "backupObjectId": 0    --备选池子物品id， 0-表示使用不是备选池的商品
            },
            ...
        },
        "refreshTime": 0,
        "refreshCount": 0,
        "groupId": 1,
        "setId": 1
    },
    "intervalTime": 10800,
    "refreshCostId": 401,
    "config": {
        "1": {           --槽位id
            "id": 1
        },
        "2": {
            "id": 2
        },
        "3": {
            "id": 3
        },
        "4": {
            "id": 4,
            "unlockCostId": 6100001
        },
        ...
    },
    "objectPool": {
        "1": {
            "id": 1,            --商品id
            "rewardId": 600001,
            "costId": 6000001
        },
        "2": {
            "id": 2,
            "rewardId": 600004,
            "costId": 6000004,
            "limit": 5
        },
        ...
    },
    "siftPool": {
        "1": {                  --商品组集合id
            "id": 1,            --商品组集合id
            "userLevel": 1,     --用户等级
            "groups": {
                "1": {
                    "id": 1,
                    "objects": {
                        "1": {
                            "slotId": 1,
                            "objectId": 1
                        },
                        "2": {
                            "slotId": 2,
                            "objectId": 2
                        },
                        ...
                    }
                },
                ...
            }
            "backupPool": {
                "1": {
                    "id": 1,
                    "rewardId": 600001,
                    "costId": 6000001,
                    "weight": 10
                },
                "2": {
                    "id": 1,
                    "rewardId": 600004,
                    "costId": 6000004,
                    "weight": 10
                },
                ...
            }
        },
        "2": {
            "id": 2,
            "userLevel": 5,
            "groups": {
            
            },
            "backupPool": {
                
            }
        },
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