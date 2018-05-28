TAF礼包系统设计
===
@(仕事中)[马克飞象, 设计, 礼包]

[TOC]

## 1. 数据结构设计

### 1.1 礼包用户数据
```
{
    "main": {
        "1": {             --商品id
            "id": 1,       --商品id
            "effectTime": 150002324,  --持续时间
            "refreshTime": 150002324, --刷新时间，配置中有刷新时间的则需要添加刷新时间
            "buyCount": 3  --购买次数，根据配置时间刷新
        },
        ...
    }
}
```

### 1.2 礼包配置
```
{
    "initData": {
        "main": {}        --增量变更，初始化为空字典
    },
    "config": {
        "1": {
            "id": 1,          --礼包id
            "productId": 1,   --商品id
            "effectTime": 7200，--持续时间
            "refreshTime": 7200, --刷新购买次数时间，0则不需要刷新
            "buyLimit": 3,    --购买上限，和refreshTime配合使用，表示在refreshTime的时间内可以购买buyLimit次数，0则没有上限，不需要刷新
            "off": 0.8,       --折扣
            "popup": {        --弹出逻辑可以配置弹出关卡，只弹出一次逻辑不用特别实现，因为关卡只能打一次，所以也礼包只会弹出一次，注意要判断是否购买过礼包，购买过礼包会影响弹出逻辑。
                "stages":[
                    {
                         "chapter":1,
                         "stage":1
                    },
                    ...
                ]
            }
        },
        ...
    }
}
```

### 1.3 商店配置修改

```
{
    "config": {
        "1": {
            "productId": 1,
            "type": "giftPack",      --增加礼包类型
            "order": 1,
            "visible": true,
            "costId": 7010,
            "rewardId": 7010,
            "title": "xxxx title",
            "desc": "xxxx desc",
            "url": "ui://CommonUI/ProductIcon1" 
        },
    }
}
```
### 1.4 解锁系统配置新增
```
{
    "giftPack" : {
        "1": {
            "id": 1,
            "unlockId": 1
        },
        ...
    }
}
```

## 2.接口设计
### 2.1 GiftPack.buy

#### 2.1.1 接口名称
购买礼包

#### 2.1.2 输入参数
```
{
    "giftPackId": 1       --礼包id
}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
        "shop": {
            "1" : {
                "id": 1,
                "buyCount": 1      --商品购买次数增加
            }
        },
        "giftPack": {
            "1": {
                "id": 1,
                "buyCount": 1,
            }
        }
        "其他模块数据变更"
    }
}
```

### 2.2 GiftPack.refresh

#### 2.2.1 接口名称
刷新礼包

#### 2.2.2 接口参数
```
{
    无
}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
        "giftPack": {
            "1": {
                "id": 1,
                "buyCount": 0,
                "effectTime": 150123125123
            }
        }
    }
}
```
