#Raid活动副本设计

## 1. 数据结构设计
### 1.1 用户数据设计
用户数据字段 `raid`

```
{
    "main": { -- 主用户数据
        "1": { --副本id
        		   "id": 1,
                "count": 2, --剩余次数
                "refreshCount": 0 -- 已购买刷新次数
        }
    },
    "refreshTime": 112124143221, ---时间戳
}
```

### 1.2 配置设计
#### 1.2.1 关系
```
1.副本入口系统有自己的解锁条件
2.各个副本内容也有自己的解锁条件
3.副本内容的各个关卡有对应的解锁条件，但是这里不走unlockSystem。由客户端判断玩家等级就可以
4.与vip特权相关，vip特权只做显示，具体逻辑在这边实现。让产品确保配置一致性
```

#### 1.2.2 配置
`raid.json`

```
{
    "initData": {
        "main": {
            "1": { -- 副本内容
                "id": 1,
                "count": 2, --剩余次数
                "refreshCount": 0 -- 已购买刷新次数
            }
        }
    },
    "config": {
        "1": { -- 副本id
            "id": 1,
            "count": 2, -- 可进入次数
            "refresh": { -- VIP
                "1": {--vip等级
                    "vipLevel": 1, -- vip等级
                    "count": 3 -- 可购买次数
                }
            },
            "title": "名字", -- 名字
            "order": 1, -- 排序
            "stage": { -- 关卡
                "1": { -- 关卡id
                    "stageId": 1,
                    "order": 1, --排序
                    "title": "名字", --名字
                    "rewardId": 2, -- 奖励
                    "teamLimit": 3, -- 队伍
                    "userLevel": 4 -- 解锁等级
                }
            }
        }
    },
    "refreshCost": {--统一的刷新购买花费
    	"1": { -- 次数
    		"count": 1 --对应次数
    		"costId": 1 -- 消耗id
    	}
    }
}
```
#### 1.2.3 关卡配置
`raidStage.json`

```
{
	"config": {
		"101": {
			"id": 101,
			"battleTeam": {
				"foreman":[
					...试炼洞穴关卡
				]
			}
		}
	}
}
```

## 2. 服务器接口设计

### 2.1 

#### 2.1.1 接口名称
raid.end

#### 2.1.2 输入参数
```
{
    "userId": 1, -- 用户id
    "raidId": 1, --副本id
    "stageId": 1, --关卡id
    "fightResult": 1/0 -- 结果 1 胜利， 0 失败
}
```
#### 2.1.3 输出参数
```
{
	"changeObject":{
	}
}
```

#### 2.2.1 接口名称
raid.buyRefresh

#### 2.2.2 输入参数
```
{
    "userId": 1, -- 用户id
    "raidId": 1, --副本id
}
```
#### 2.2.3 输出参数
```
{
	"changeObject":{
	}
}
```
