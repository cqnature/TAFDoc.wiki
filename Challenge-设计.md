#成就系统设计

## 1. 数据结构设计
### 1.1 用户数据设计
用户数据字段 `challenge`
```
{
    "main": {
        "1": { -- 成就id
            "id": 1, -- 成就id
            "condition": { -- 对应配置条件
                "1": { -- 条件id
                    "claim": false -- 是否领取
                    "count": 0, -- 累计次数或者等级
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
type = {
	upgradeUserLevel = 用户等级升级指定等级
	unlockMantoLayer = 解锁指定矿层
	replaceMantoForemanCount = 更换矿层牛仔次数
	complexCount = 合成次数
	upgradeForemanLevel = 升级任意监工指定等级
	foremanMaxLevelCount = 任意满级监工个数
	upgradeForemanGrade = 监工升到指定星级
	upgradeEquipmentLevel = 装备升级指定等级
	completeTradeCount = 完成订单次数
	completeSuperTradeCount = 完成超级订单次数
	passChapter = 通过章节关卡
	westShopBuyCount = 西部商店购买次数
	leagueMedalCount = 累计联盟勋章次数
	cupRankVictoryCount = 总榜胜利次数
	completeAlianceTradeCount = 完成联盟订单次数
	hasFriendsCount = 累计拥有朋友个数
	upgradeVIPLevel = 提升VIP指定等级
	promoteLeague = 晋升到指定联赛id
	collectOreCount = 挖出指定矿石id的个数
	unlockOreCount = 解锁多种矿石
	unlockComplexCount = 解锁多种合成物
	leaguePlunderGoldCount = 联赛掠夺金币累计
	equipmentGradeMaxLevel = 指定装备星级满级
        foremanGradeMaxLevelCount = 牛仔指定星级满级累计
        foremanGradeAndLevelCount = 指定牛仔X个X星X级
        passChapterAndStage = 通过某章某关

}
```

```
{
    "initData": {
        "main": {
            "1": {
                "id": 1,
                "condition": {
                    "1": {
                        "claim": false,
                        "count": 0,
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