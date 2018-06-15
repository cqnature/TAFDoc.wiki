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
      "1": {--订单槽id
        "id": 1,
        "unlocked": false,
        "configId": 0,
        "createLevel": 1,
        "superTradeMultiple": 1,
        "superTradeEndTime": 0
      }
    },
    "orderGroup": {--订单分组信息
      "createLevel": 0,--exchange分组创建等级
      "createPercent": 0,--exchange分组创建百分比
      "configId": 0,--分组配置id
      "remainTradeId": [4, 5]--剩余未完成订单配置id
    },
    "exchangeGroup": {    --exchange分组信息
      "refreshTime": 0,--exchange分组最后刷新时间，时间戳
      "createLevel": 0,--exchange分组创建等级
      "createPercent": 0,--exchange分组创建百分比
      "configId": 0,--exchange分组配置id
      "remainTradeId": [4, 5]--exchange剩余未完成订单配置id
    },
    "completeCount": 0,
    "currentTradeId": 0,
    "superTradeList": {}
  },
  "config": {
    "1": {
      "id": 1,
      "type": "trade"
    }
  },
  "orderGroup": {    --订单分组配置
    "1": {    --等级
      "100": {    --百分比，数字
        "groupId": {    --分组包含订单id信息
          "1": [    --分组配置id
            1,     --订单configId
            2,
            3
          ]
        }
      }
    }
  },
  "exchangeGroup": {    --exchange分组配置
    "1": {    --等级
      "30": {    --百分比，数字
        "groupId": {    --分组包含订单id信息
          "1": [    --分组配置id
            1,     --订单configId
            2,
            3
          ]
        }
      }
    }
  },
  "orderPools": {    --订单配置
    "1": {    --等级
      "1": {    --order订单Id
        "id": 1,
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
  "exchangePools": {    --exchange订单配置
    "1": {    --等级
      "1": {    --order订单Id
        "id": 1,
        "rewardId": 5001,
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
```