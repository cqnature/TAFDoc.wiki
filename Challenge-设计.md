#成就系统设计

## 1. 数据结构设计
### 1.1 用户数据设计
用户数据字段 `challenge`
```
{
    "main": {
        "1": { -- 成就id
            "id": 1, -- 成就id
            "count": 0, -- 累计次数或者等级
            "condition": { -- 对应配置条件
                "1": { -- 条件id
                    "claim": false -- 是否领取
                }
            }
        }
    }
}
```

### 1.2 配置设计
#### 1.2.1 vip配置
`challenge.json`
```
{
    "initData": {
        "main": {
            "1": {
                "id": 1,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
           }
        }
    },
    "config": {
        "1": { -- 成就id
            "condition": { -- 条件
                "1": { -- 条件id
                    "id": 1, --条件id
                    "rewardId": 2, -- 奖励id
                    "value": 3 -- 对应数值 等级或累计次数
                },
                "2": {
                    "id": 2,
                    "rewardId": 2,
                    "value": 5
                },
                "3": {
                    "id": 3,
                    "rewardId": 2,
                    "value": 7
                },
                "4": {
                    "id": 4,
                    "rewardId": 2,
                    "value": 9
                },
                "5": {
                    "id": 5,
                    "rewardId": 2,
                    "value": 12
                },
                "6": {
                    "id": 6,
                    "rewardId": 2,
                    "value": 15
                }
            },
            "type": "upgradeUserLevel", -- 类型表示升级用户等级
            "iconUrl": "",
            "id": 1,
            "desc": "描述",
            "title": "升级成就",
            "order": 1
        }
    }
}
```


## 2. 服务器接口设计

### 2.1 

#### 2.1.1 接口名称
challenge.getReward

#### 2.1.2 输入参数
```
{
    "userId": 1,      -- 用户id
    "challengeId": 1
}
```
#### 2.1.3 输出参数
```
{
	"changeObject":{
	}
}
```