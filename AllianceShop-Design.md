TAF联盟商店系统设计
===
@(仕事中)[马克飞象, 设计, 联盟商店]

[TOC]

## 1. 数据结构设计

### 1.1 联盟商店用户数据
```
{
    "main": {
        "1": {             --商品id
            "id": 1,       --商品id
            "currentCount": 1,  --当前购买个数
            "refreshTime": 15000023234   --刷新库存时间
        },
        ...
    }
}
```

### 1.3 联盟商店配置
```
{
    "initData": {
        "main": {
            "1": {             --商品id
                "id": 1,       --商品id
                "currentCount": 1,  --当前购买个数
                "refreshTime": 15000023234   --刷新库存时间
            },
            ...
        }
    },
    "config": {
        "1": {
            "id": 1,      --商品id
            "limit": 2,   --库存上限
            "refreshTime": 600   --刷新间隔
        },
        ...
    }
}
```

### 1.4 商店配置修改

```
{
    "config": {
        "1": {
            "productId": 1,
            "type": "allianceShop",      --增加联盟商店类型
            "order": 1,
            "visible": true,
            "costId": 7010,
            "rewardId": 7010,
            "title": "xxxx title",
            "desc": "xxxx desc",
            "url": "ui://CommonUI/TicketIcon" 
        },
    }
}
```

## 2.接口设计
### 2.1 AllianceShop.buyProduct

#### 2.1.1 接口名称
购买商品

#### 2.1.2 输入参数
```
{
    "productId": 1       --商品id
}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
        "allianceShop": {
            "1" : {
                "currentCount": 3,
                "refreshTime": 1500003234
            }
        }
    }
}
```
