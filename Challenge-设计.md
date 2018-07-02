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
        },
        "2": {
            "id": 2,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "3": {
            "id": 3,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "4": {
            "id": 4,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "5": {
            "id": 5,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "6": {
            "id": 6,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "7": {
            "id": 7,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "8": {
            "id": 8,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "9": {
            "id": 9,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "10": {
            "id": 10,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "11": {
            "id": 11,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "12": {
            "id": 12,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "13": {
            "id": 13,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "14": {
            "id": 14,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "15": {
            "id": 15,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "16": {
            "id": 16,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
                }
            }
        },
        "17": {
            "id": 17,
            "count": 0,
            "condition": {
                "1": {
                    "claim": false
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
            },
            "2": {
                "id": 2,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "3": {
                "id": 3,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "4": {
                "id": 4,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "5": {
                "id": 5,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "6": {
                "id": 6,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "7": {
                "id": 7,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "8": {
                "id": 8,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "9": {
                "id": 9,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "10": {
                "id": 10,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "11": {
                "id": 11,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "12": {
                "id": 12,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "13": {
                "id": 13,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "14": {
                "id": 14,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "15": {
                "id": 15,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "16": {
                "id": 16,
                "count": 0,
                "condition": {
                    "1": {
                        "claim": false
                    }
                }
            },
            "17": {
                "id": 17,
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
        },
        "2": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "unlockMantoLayer",
            "iconUrl": "",
            "id": 2,
            "desc": "描述",
            "title": "矿层开启成就",
            "order": 2
        },
        "3": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "replaceMantoForemanCount",
            "iconUrl": "",
            "id": 3,
            "desc": "描述",
            "title": "更换矿层上牛仔次数成就",
            "order": 3
        },
        "4": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "complexCount",
            "iconUrl": "",
            "id": 4,
            "desc": "描述",
            "title": "合成合成物次数成就",
            "order": 4
        },
        "5": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "upgradeForemanLevel",
            "iconUrl": "",
            "id": 5,
            "desc": "描述",
            "title": "养成牛仔等级成就",
            "order": 5
        },
        "6": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "foremanMaxLevelCount",
            "iconUrl": "",
            "id": 6,
            "desc": "描述",
            "title": "牛仔满级成就",
            "order": 6
        },
        "7": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "upgradeForemanGrade",
            "iconUrl": "",
            "id": 7,
            "desc": "描述",
            "title": "牛仔星级养成成就",
            "order": 7
        },
        "8": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "upgradeEquipmentLevel",
            "iconUrl": "",
            "id": 8,
            "desc": "描述",
            "title": "养成装备等级成就",
            "order": 8
        },
        "9": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "completeTradeCount",
            "iconUrl": "",
            "id": 9,
            "desc": "描述",
            "title": "累计完成订单次数成就",
            "order": 9
        },
        "10": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "completeSuperTradeCount",
            "iconUrl": "",
            "id": 10,
            "desc": "描述",
            "title": "累计完成超级订单次数成就",
            "order": 10
        },
        "11": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "passChapter",
            "iconUrl": "",
            "id": 11,
            "desc": "描述",
            "title": "通过章节成就",
            "order": 11
        },
        "12": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "westShopBuyCount",
            "iconUrl": "",
            "id": 12,
            "desc": "描述",
            "title": "累计西部商店购买次数成就",
            "order": 12
        },
        "13": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "leagueMedalCount",
            "iconUrl": "",
            "id": 13,
            "desc": "描述",
            "title": "累计联赛获取奖牌个数成就",
            "order": 13
        },
        "14": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "cupRankVictoryCount",
            "iconUrl": "",
            "id": 14,
            "desc": "描述",
            "title": "累计总榜胜利次数成就",
            "order": 14
        },
        "15": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "completeAlianceTradeCount",
            "iconUrl": "",
            "id": 15,
            "desc": "描述",
            "title": "累计完成联盟订单次数成就",
            "order": 15
        },
        "16": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "hasFriendsCount",
            "iconUrl": "",
            "id": 16,
            "desc": "描述",
            "title": "累计拥有好友次数成就",
            "order": 16
        },
        "17": {
            "condition": {
                "1": {
                    "id": 1,
                    "rewardId": 2,
                    "value": 3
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
            "type": "upgradeVIPLevel",
            "iconUrl": "",
            "id": 17,
            "desc": "描述",
            "title": "累计VIP等级成就",
            "order": 17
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