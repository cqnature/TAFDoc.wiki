TAF矿层广告系统设计
===
@(仕事中)[马克飞象, 设计, 广告, 矿层广告]

[TOC]

## 1. 数据结构设计
模块名：`adModule`

### 1.1 矿层广告用户数据
```
{
    "speedGoldLineAd": {
        "cooldown": 15003244523，
        "startTime": 15003242523,
        "endTime": 15003244523
    },
    "upgradeCowboyAd": {
        "1" : {
            "cooldown": 15003244523
        },
        ...
    }
}
```

### 1.2 矿层广告redis数据
```
{
    "redisData": {
        "adModule": {
            "spinMantoRewardCount": 1     --已观看次数
        },
        ...
    }
}
```

### 1.3 矿层广告配置
```
{
    "config": {
        "adRewards": {},
        "spinMantoReward": {},
        "speedGoldLineAd": {
            "cooldown": 28800,
            "effectTime": 60,
            "speed": 5
        },
        "upgradeCowboyAd": {
            "1": {
                "defaultGrade": 1,
                "upgradeGrade": 2,
                "upgradeLevel": 1,
                "cooldown": 28800
            }
        }
    }
}
```

### 1.4 牛仔广告用户数据
```
{
	"initData": {
		"upgradeCowboyAd": {
            "1": { -- 星级
                "sequenceId": 0, -- 序列id
                "cooldown": 0 -- 冷却时间
            }
        }
	}
}
```

### 1.5 矿层广告配置
```
{
	"config": {
        "upgradeCowboyAd": {
            "1": { -- 星级
                "sequence": [ -- 序列
                    {
                        "sequenceId": 1, -- 序列id
                        "grade": 1, -- 星级
                        "level": 5, -- 等级
                        "costId": 1 -- 消耗美元
                    },
                    {
                        "sequenceId": 2,
                        "grade": 1,
                        "level": 10,
                        "costId": 1
                    }
                ],
                "weight": { -- 权重表
                    "1": {
                        "weightId": 1, -- 权重id
                        "grade": 1, -- 星级
                        "level": 5, -- 等级
                        "weight": 10, -- 权重
                        "costId": 1 -- 消耗美元
                    },
                    "2": {
                        "weightId": 2,
                        "grade": 1,
                        "level": 10,
                        "weight": 10,
                        "costId": 1
                    }
                },
                "cooldown": 14400 -- 间隔时间
            }
        }
    }
}
```


## 2.接口设计
### 2.1 AdModule.spinMantoReward

#### 2.1.1 接口名称
抽取矿层广告奖励

#### 2.1.2 输入参数
```
{

}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
    }
}
```

### 2.2 AdModule.speedGoldLine

#### 2.2.1 接口名称
观看矿层加速金币产量广告

#### 2.2.2 输入参数
```
{

}
```

#### 2.2.3 输出参数
```
{
    "changeObject": {
	    "productLine": {
	    },
	    "adModule": {
	    }
    }
}
```

### 2.3 AdModule.upgradeCowboy

#### 2.3.1 接口名称
观看获取牛仔后升级牛仔广告

#### 2.3.2 输入参数
```
{
	"foremanId": 1,
	"type": "cost/ad", -- 类型
	"sequenceId": 1, -- 如果是序列就是有这个id
	"weightId": 1, -- 
}
```

#### 2.3.3 输出参数
```
{
    "changeObject": {
	    "foreman": {
	    },
	    "adModule": {
	    }
    }
}
```
