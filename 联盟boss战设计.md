#联盟boss战设计

## 1. 数据结构设计
### 1.1 用户数据设计
用户数据字段 `alliance`

```
{
    "allianceId":0,
    "contribution":0,
    "bossInCount": 1, --剩余进入次数
}
```
### 1.2 联盟公共数据
整个联盟的公共数据

```
	"bossRefreshTime": 11111
    "bossOpenPrivilege": 0,1 0-所有人，1-副盟主 开启权限
    "boss": {
    	"1":{ -- 波数id
    		"health":11111, -- 剩余生命值
    		"level":1 --当前等级 指第几波
    		"userIds":[  //--参与者id
    				11212
    		]
    	}
    "bossDamageRank": [ -- 服务器排好序 英文这个跟结算相关··客户端排序的话 相同伤害的顺序会变~
    	{
    				"userId":111,
    				"damage":1111
    			}
    ]
    }
```

### 1.2 配置设计
#### 1.2.1 配置
`alliance.json`

```
{
	"initData":{
	     "allianceId":0,
        "contribution":0,
        "bossPrivilege": 0,1 0-所有人，1-副盟主
	},
	"boss": {
		"finalTime":77777, -- 结算时间
		"settleTime":7777, -- 正在结算的时间
		"buyInCostId": 1, -- 购买进入次数
		"bossIndex": [
			{
				"stageId":1, -- 关卡id
				"damge":11111, --伤害
				"health":99999, -- 生命值
				"battleRewardId":1, -- 参与奖
				"killRewardId":1 --击杀奖励
			}	
		],
		"rank":[ -- 排名奖励 跟总榜一样
			{
				"minRank":1, --
				"maxRanl":1,
				"rewardId":{ -- 奖励id
					"1": { -- 击杀boss个数
						"rewardId":1, -- 奖励id
						"count": 1 -- 次数
					}
				}
			}
		]
	}
}
```
#### 1.2.3 关卡配置
`allianceBossStage.json`

```
{
	"config": {
		"101": {
			"id": 101,
			"battleTeam": {
				"foreman":[
					...				]
			}
		}
	}
}
```

## 2. 服务器接口设计

### 2.1 

#### 2.1.1 接口名称
alliance.bossOpen

#### 2.1.2 输入参数
```
{
    "userId": 1, -- 用户id
}
```
#### 2.1.3 输出参数
```
{
	"allianceInfo":{
	}
}
```

#### 2.2.1 接口名称
alliance.bossEnd
要传bossId 避免别人击杀了boss切换到下一个了 伤害值计算到下一个
可以咨询产品 是否还算击杀奖励
#### 2.2.2 输入参数
```
{
    "userId": 1, -- 用户id
    "damage": 1, --副本id
    "bossId": 111
}
```
#### 2.2.3 输出参数
```
{
	"allianceInfo":{
	}
}
```

#### 2.3.1 接口名称
alliance.battle

```
{
	"userId":1,
	"costDollar":true -- 是否花美元进入
}
```

#### 2.3.2 输出参数
```
{
	"changeObject":{
	}
}
```

#### 2.4.1 接口名称
alliance.getBossInfo

```
{
	"userId": 1,
}
```

#### 2.4.2 输出参数
```
{
	"allianceInfo":{
		具体看UI展示
	}
}
```
