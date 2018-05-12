TAF联盟系统设计
===
@(仕事中)[马克飞象, 设计, 联盟]

[TOC]

## 1. 数据结构设计
### 1.1 联盟数据库设计
```
{
    "allianceId": 1,       --联盟id
    "name": "PeakX",       --联盟名字，最小和最大字符数限制要和美术，策划沟通
    "desc": "PeakX Desc",  --联盟描述
    "joinType": 1,         --加入类型：0-直接加入  1-加入需要审核 2-不可加入
    "minLevel": 10,        --最低等级
    "lastMemberLoginTime": 13135454,    --成员最后登录时间
    "createTime": 44464646,             --联盟创建时间
    "allUserId": [1,2,3],       --全部用户id
    "symbol": 1,                --联盟徽章
    "role": {              --角色
        "leader": {        --首领
            "userId": 1,   --用户id
            "sendMailTime": 3562543446       --邮件恢复时间
        },
        "coLeader": {       --副首领
            "2": {
                "userId": 2,
                "sendMailTime": 355435646
            }
        },
        "mayor": {       --警长
            "3": {
                "userId": 3,
                "sendMailTime": 325425646
            }
        }
    },
    "application": {       --申请信息
        "1": {       --用户id
            "userId": 1,
            "info": "ok,cool!",       --申请备注
            "applyTime": 24464864       --申请时间
        }
    },
    "activity": {       --活动
        "trade": {     --联盟订单
            "sequence": {     --订单序列信息
                "sequenceId": 1,
                "sequenceIndex": 0
            },
            "last": {},     --上一周期联盟订单信息，与 current结构相同, current切换到last是在cooldown结束，当有玩家查看或者开启新订单的时候触发
            "current": {     --当前周期联盟订单信息，与 current结构相同
                "cooldown": 4525425,     --cd完成时间戳
                "deadline": 4525425,     --订单截止时间戳
                "order": {     --联盟订单信息
                    "1": {     --对应联盟订单配置id
                        "configId": 1,  --订单池id
                        "donate": {     --捐献记录 userId 对应 贡献捐献数量
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    },
                    "2": {
                        "configId": 2,   --订单池id
                        "donate": {
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    }
                }
            }
        }
    },
    "effective":1    --联盟是否有效  1：有效，0：无效
}
```

### 1.2 联盟用户数据
```
{
    "allianceId": 1    --联盟id
}
```

### 1.3 联盟配置
```
{
    "initData": {
        "allianceId": 0      --0代表没有联盟
    },
    "config": {
        "emailInterval": 86400, --邮件发送间隔
        "symbolCount": 5,     --预置图标个数
        "memberLimit": 50,     --成员个数限制
        "createCostId": 1,     --创建联盟消耗id
        "authority": {         --权限配置
            "leader": 16383,    --首领权限，等于拥有的各个权限值求和。
            "coLeader": 16235,   --副首领权限，等于拥有的各个权限值求和。
            "mayor": 7712,      --警长权限，等于拥有的各个权限值求和。
            "member": 6144       --成员权限，等于拥有的各个权限值求和。
        },
        "authorityIds": {      --权限id，用于代码中枚举定义的参考，实际配置中不会配置进去。
            "settings": 1,
            "email": 2,
            "promoteToLeader": 4,
            "promoteToCoLeader": 8,
            "demoteToMayor": 16,
            "promoteToMayor": 32,
            "demoteToMember": 64,
            "kickCoLeader": 128,
            "kickMayer": 256,
            "kickMember": 512,
            "processApplication": 1024,
            "viewApplication": 2048,
            "chat": 4096,
            "startTrade": 8192
        }
    }
}
```

### 1.4 联盟订单配置

```
{
    "config": {
        "deadline": 604800,    --完成订单截止时间
        "cooldown": 648000,    --订单冷却时间，从订单开始以后算起
        "sequence": {          --订单的序列
            "start": 1,        --接入订单的开始序列id
            "end": 1,          --接入订单的结束序列id
            "loopStart": 2,    --循环订单的开始序列id
            "loopEnd": 2,      --循环订单的结束序列id
            "list": {          --订单序列列表
                "1": [         --订单序列id
                    [
                        101,   --订单id
                        102    --订单id
                    ]
                ],
                "2": [
                    [
                        101,
                        102
                    ]
                ]
            }
        }
    },
    "pools": {
        "101": {          --订单id
            "id": 101,       --订单id
            "baseRewardId": 2001,   --参与奖励
            "ranks": [              --排名奖励
                {
                    "minRank": 1,     --排名范围最小值
                    "maxRank": 1,     --排名范围最大值
                    "rewardId": 1     --奖励id
                }
            ],
            "list": [                 --订单要求内容
                {
                    "key": "ore1",
                    "count": 2
                }
            ]
        }
    }
}
```

## 2.接口设计
### 2.1 Alliance.getInfo

#### 2.1.1 接口名称
获取联盟信息

#### 2.1.2 输入参数
```
{
    "allianceId": 1       --联盟id
}
```

#### 2.1.3 输出参数
```
{
    "allianceId": 1,       --联盟id
    "name": "PeakX",       --联盟名字
    "desc": "PeakX Desc",  --联盟描述
    "joinType": 1,         --加入类型：0-直接加入  1-加入需要审核 2-不可加入
    "minLevel": 10,        --最低等级
    "lastMemberLoginTime": 13135454,    --成员最后登录时间
    "createTime": 44464646,             --联盟创建时间
    "allUserId": [1,2,3],       --全部用户id
    "symbol": 1,                --联盟徽章
    "role": {              --角色
        "leader": {        --首领
            "userId": 1,   --用户id
            "sendMailTime": 3562543446       --邮件恢复时间
        },
        "coLeader": {       --副首领
            "2": {
                "userId": 2,
                "sendMailTime": 355435646
            }
        },
        "mayor": {       --警长
            "3": {
                "userId": 3,
                "sendMailTime": 325425646
            }
        }
    },
    "application": {       --申请信息
        "1": {       --用户id
            "userId": 1,
            "info": "ok,cool!",       --申请备注
            "applyTime": 24464864       --申请时间
        }
    },
    "activity": {       --活动
        "trade": {}     --明细见数据结构设计
    },
    "effective": 1    --联盟是否有效  1：有效，0：无效
}
```

### 2.2 Alliance.create

#### 2.2.1 接口名称
创建联盟

#### 2.2.2 输入参数
```
{
    "userId": 1           --用户id
    "name": "PeakX",      --联盟名称
    "desc": "PeakX Desc", --联盟描述
    "symbol": 1,          --联盟标志id
    "joinType": 1,        --加入类型
    "minLevel": 10,       --加入最小等级
}
```

#### 2.2.3 输出参数
```
{
    "changeObject": {
        "resource": {
            "2" : {
                "count": 20    --美元个数
            }
        },
        "alliance": {
            "allianceId": 1    --联盟id
        }
    },
    "allianceData": {
        "allianceId": 1,       --联盟id
        "name": "PeakX",       --联盟名字
        "desc": "PeakX Desc",  --联盟描述
        "joinType": 1,         --加入类型：0-直接加入  1-加入需要审核 2-不可加入
        "minLevel": 10,        --最低等级
        "lastMemberLoginTime": 13135454,    --成员最后登录时间
        "createTime": 44464646,             --联盟创建时间
        "allUserId": [1,2,3],       --全部用户id
        "symbol": 1,                --联盟徽章
        "role": {              --角色
            "leader": {        --首领
                "userId": 1,   --用户id
                "sendMailTime": 3562543446       --邮件恢复时间
            },
            "coLeader": {       --副首领
                "2": {
                    "userId": 2,
                    "sendMailTime": 355435646
                }
            },
            "mayor": {       --警长
                "3": {
                    "userId": 3,
                    "sendMailTime": 325425646
                }
            }
        },
        "application": {       --申请信息
            "1": {       --用户id
                "userId": 1,
                "info": "ok,cool!",       --申请备注
                "applyTime": 24464864       --申请时间
            }
        },
        "activity": {       --活动
            "trade": {}     --明细见数据结构设计
        },
        "effective": 1    --联盟是否有效  1：有效，0：无效
    }
}
```

### 2.3 Alliance.recommend

#### 2.3.1 接口名称
获取推荐联盟

#### 2.3.2 输入参数
```
{
    "userId": 1       --用户id
}
```

#### 2.3.3 输出参数
```
[
    {
        "allianceId": 1,       --联盟id
        "name": "PeakX",       --联盟名字
        "memberCount": 38,     --全部用户id
        "symbol": 1,           --联盟徽章
    },
    ...
]
```

### 2.4 Alliance.join

#### 2.4.1 接口名称
加入联盟

#### 2.4.2 输入参数
```
{
    "userId": 1,              --用户id
    "allianceId": 1,          --联盟id
    "info": "xxxxx",          --申请描述 
    "allianceId":1            --联盟id  
}
```

#### 2.4.3 输出参数
如果是已经申请过并等待审批中的状态，服务器会返回个正数的错误码表示正在审批。
```
{
    "changeObject": {
        "alliance": {
            "allianceId": 1    --联盟id
        }
    },
    "allianceData": {
        "allianceId": 1,       --联盟id
        "name": "PeakX",       --联盟名字
        "desc": "PeakX Desc",  --联盟描述
        "joinType": 1,         --加入类型：0-直接加入  1-加入需要审核 2-不可加入
        "minLevel": 10,        --最低等级
        "lastMemberLoginTime": 13135454,    --成员最后登录时间
        "createTime": 44464646,             --联盟创建时间
        "allUserId": [1,2,3],       --全部用户id
        "symbol": 1,                --联盟徽章
        "role": {              --角色
            "leader": {        --首领
                "userId": 1,   --用户id
                "sendMailTime": 3562543446       --邮件恢复时间
            },
            "coLeader": {       --副首领
                "2": {
                    "userId": 2,
                    "sendMailTime": 355435646
                }
            },
            "mayor": {       --警长
                "3": {
                    "userId": 3,
                    "sendMailTime": 325425646
                }
            }
        },
        "application": {       --申请信息
            "1": {       --用户id
                "userId": 1,
                "info": "ok,cool!",       --申请备注
                "applyTime": 24464864       --申请时间
            }
        },
        "activity": {       --活动
            "trade": {}     --明细见数据结构设计
        },
        "effective": 1    --联盟是否有效  1：有效，0：无效
    }
}
```

### 2.5 Alliance.search

#### 2.5.1 接口名称
搜索联盟

#### 2.5.2 输入参数
```
{
    "userId": 1,        --用户id
    "name": "xxxx"      --搜索名称
}
```

#### 2.5.3 输出参数
```
[
    {
        "allianceId": 1,       --联盟id
        "name": "PeakX",       --联盟名字
        "memberCount": 38,     --全部用户id
        "symbol": 1,           --联盟徽章
    },
    ...
]
```

### 2.6 Alliance.quit

#### 2.6.1 接口名称
退出联盟

#### 2.6.2 输入参数
```
{
    "userId": 1         --用户id
    "allianceId":1      --联盟id 
}
```

#### 2.6.3 输出参数
```
{
    "changeObject": {
        "alliance": {
            "allianceId": 0    --联盟id
        }
    }
}
```

### 2.7 Alliance.modifySettings

#### 2.7.1 接口名称
修改联盟配置

#### 2.7.2 输入参数
```
{
    "userId": 1,          --用户id
    "desc": "PeakX Desc", --联盟描述，可选参数
    "symbol": 1,          --联盟标志id，可选参数
    "joinType": 1,        --加入类型，可选参数
    "minLevel": 10,       --加入最小等级，可选参数
    "allianceId":1        --联盟id 
}
```

#### 2.7.3 输出参数
```
{
    "result": true         --是否修改成功, 客户端自行修改数据
}
```

### 2.8 Alliance.changeRole

#### 2.8.1 接口名称
管理成员

#### 2.8.2 输入参数
```
{
    "userId": 1,            --用户id
    "targetUserId": 2,      --目标用户id
    "role": "leader",       --变更后的角色 leader/coLeader/mayor/member
    "allianceId": 1         --联盟id
}
```

#### 2.8.3 输出参数
```
{
    "allianceData": {
        "allUserId": [1,2,3],  --全部用户id，踢人时返回
        "role": {              --角色信息全量返回
            "leader": {        --首领
                "userId": 1,   --用户id
                "sendMailTime": 3562543446       --邮件恢复时间
            },
            "coLeader": {       --副首领
                "2": {
                    "userId": 2,
                    "sendMailTime": 355435646
                }
            },
            "mayor": {       --警长
                "3": {
                    "userId": 3,
                    "sendMailTime": 325425646
                }
            }
        }
    }
}
```

### 2.9 Alliance.confirmApplication

#### 2.9.1 接口名称
确认申请

#### 2.9.2 输入参数
```
{
    "userId": 1,
    "targetUserId": 2,
    "confirm": 0,            --是否确认 0-拒绝，1-确认
    "allianceId":1        --联盟id 
}
```

#### 2.9.3 输出参数
```
{
    "allianceData": {
        "allUserId": [1,2],     --用户id
        --删除申请数据客户端自己做
    }
}
```

### 2.10 Alliance.sendMail

#### 2.10.1 接口名称
发送邮件

#### 2.10.2 输入参数
```
{
    "userId": 1,            --用户id
    "title": "xxxx",        --标题
    "content": "xxxx",       --内容
    "allianceId": 1    --联盟id
}
```

#### 2.10.3 输出参数
```
{
    "allianceData": {
        "role": {              --角色信息全量返回
            "leader": {        --首领
                "userId": 1,   --用户id
                "sendMailTime": 3562543446       --邮件恢复时间
            },
            "coLeader": {       --副首领
                "2": {
                    "userId": 2,
                    "sendMailTime": 355435646
                }
            },
            "mayor": {       --警长
                "3": {
                    "userId": 3,
                    "sendMailTime": 325425646
                }
            }
        }
    }
}
```

### 2.11 Alliance.startTrade

#### 2.11.1 接口名称
开启订单活动-装火车

#### 2.11.2 输入参数
```
{
    "userId": 1,            --用户id
    "allianceId": 1         --联盟id
}
```

#### 2.11.3 输出参数
```
{
    "activity": {
        "trade": {     --联盟订单
            "sequence": {     --订单序列信息
                "sequenceId": 1,
                "sequenceIndex": 0
            },
            "last": {},     --上一周期联盟订单信息，与 current结构相同, current切换到last是在cooldown结束，当有玩家查看或者开启新订单的时候触发
            "current": {     --当前周期联盟订单信息，与 current结构相同
                "cooldown": 4525425,     --cd完成时间戳
                "deadline": 4525425,     --订单截止时间戳
                "order": {     --联盟订单信息
                    "1": {     --对应联盟订单配置id
                        "configId": 1,  --订单池id
                        "donate": {     --捐献记录 userId 对应 贡献捐献数量
                            "1": 100
                        }
                    },
                    "2": {
                        "configId": 2,   --订单池id
                        "donate": {
                            "1": 100
                        }
                    }
                }
            }
        }
    }
}
```

### 2.12 Alliance.donateTrade

#### 2.12.1 接口名称
给订单贡献进度

#### 2.12.2 输入参数
```
{
    "userId": 1,     --用户id
    "allianceId": 1, --联盟id
    "tradeConfigId": 1,    --订单id
    "donateCount": 10      --donate个数
}
```

#### 2.12.3 输出参数
```
{
    "changeObject": {     --矿石合成物变化的changeObject
    },
    "donateCount": 5      --实际贡献个数，可能少于入参中的个数
}
```

### 2.13 Alliance.claimTradeReward

#### 2.13.1 接口名称
领取订单奖励

#### 2.13.2 输入参数
```
{
    "userId": 1,           --用户id
    "allianceId": 2.       --联盟id
    "tradeConfigId": 3           --订单id
}
```

#### 2.13.3 输出参数
```
{
    "changeObject": {       --奖励物品变化
    },
    "claim": [1, 2]         --已领取奖励用户id
}
```

### 2.14 Alliance.kickMember

#### 2.14.1 接口名称
踢人

#### 2.14.2 输入参数
```
{
    "userId": 1,            --用户id
    "kickUserId": 2,        --被踢用户id
    "allianceId": 1    --联盟id
}
```
#### 2.14.3 输出参数
```
{
    "allianceData": {
        "allUserId": [1,2], --联盟成员
        "role": {              --角色
            "leader": {        --首领
                "userId": 1,   --用户id
                "sendMailTime": 3562543446       --邮件恢复时间
            },
            "coLeader": {       --副首领
                "2": {
                    "userId": 2,
                    "sendMailTime": 355435646
                }
            },
            "mayor": {       --警长
                "3": {
                    "userId": 3,
                    "sendMailTime": 325425646
                }
            }
        }
    }
}
```

## 3. 推送接口设计

### 3.1 AllianceMessage.join

#### 3.1.1 接口名称
推送成员加入消息

#### 3.1.2 输出参数
```
{
    "allianceData": {
        "allUserId": [1,2,3],       --全部用户id
    }
}
```

### 3.2 AllianceMessage.modifySettings

#### 3.2.1 接口名称
推送修改配置消息

#### 3.2.2 输出参数
```
{
    "allianceData": {
        "allianceId":1        --联盟id 
        "desc": "PeakX Desc", --联盟描述，可选
        "symbol": 1,          --联盟标志id，可选
        "joinType": 1,        --加入类型，可选
        "minLevel": 10,       --加入最小等级，可选
    }
}
```

### 3.3 AllianceMessage.quit

#### 3.3.1 接口名称
推送成员退出消息

#### 3.3.2 输出参数
```
{
    "allianceData": {
        "allUserId": [1,2,3],       --全部用户id
        "role": {              --角色
            "leader": {        --首领
                "userId": 1,   --用户id
                "sendMailTime": 3562543446       --邮件恢复时间
            },
            "coLeader": {       --副首领
                "2": {
                    "userId": 2,
                    "sendMailTime": 355435646
                }
            },
            "mayor": {       --警长
                "3": {
                    "userId": 3,
                    "sendMailTime": 325425646
                }
            }
        }
    }
}
```

### 3.4 AllianceMessage.managerRole

#### 3.4.1 接口名称
推送成员退出消息

#### 3.4.2 输出参数
```
{
    "allianceData": {
        "role": {              --角色
            "leader": {        --首领
                "userId": 1,   --用户id
                "sendMailTime": 3562543446       --邮件恢复时间
            },
            "coLeader": {       --副首领
                "2": {
                    "userId": 2,
                    "sendMailTime": 355435646
                }
            },
            "mayor": {       --警长
                "3": {
                    "userId": 3,
                    "sendMailTime": 325425646
                }
            }
        }
    }
}
```

### 3.5 AllianceMessage.application

#### 3.5.1 接口名称
推送成员请求加入消息

#### 3.5.2 输出参数
```
{
    "allianceData": {
        "application": {       --申请信息
            "1": {       --用户id
                "userId": 1,
                "info": "ok,cool!",       --申请备注
                "applyTime": 24464864       --申请时间
            }
        }
    }
}
```

### 3.6 AllianceMessage.startTrade

#### 3.6.1 接口名称
推送开启订单消息

#### 3.6.2 输出参数
```
{
    "activity": {
        "trade": {     --联盟订单
            "sequence": {     --订单序列信息
                "sequenceId": 1,
                "sequenceIndex": 0
            },
            "last": {},     --上一周期联盟订单信息，与 current结构相同, current切换到last是在cooldown结束，当有玩家查看或者开启新订单的时候触发
            "current": {     --当前周期联盟订单信息，与 current结构相同
                "cooldown": 4525425,     --cd完成时间戳
                "deadline": 4525425,     --订单截止时间戳
                "order": {     --联盟订单信息
                    "1": {     --对应联盟订单配置id
                        "configId": 1,  --订单池id
                        "donate": {     --捐献记录 userId 对应 贡献捐献数量
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    },
                    "2": {
                        "configId": 2,   --订单池id
                        "donate": {
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    }
                }
            }
        }
    }
}
```

### 3.7 AllianceMessage.donateTrade

#### 3.7.1 接口名称
推送贡献订单消息

#### 3.7.2 输出参数
```
{
    "activity": {
        "trade": {     --联盟订单
            "current": {     --当前周期联盟订单信息，与 current结构相同
                "cooldown": 4525425,     --cd完成时间戳
                "deadline": 4525425,     --订单截止时间戳
                "order": {     --联盟订单信息
                    "1": {     --对应联盟订单配置id
                        "configId": 1,  --订单池id
                        "donate": {     --捐献记录 userId 对应 贡献捐献数量
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    },
                    "2": {
                        "configId": 2,   --订单池id
                        "donate": {
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    }
                }
            }
        }
    }
}
```

### 3.8 AllianceMessage.kickMember

#### 3.8.1 接口名称
推送成员加入消息

#### 3.8.2 输出参数
```
{
    "allianceData": {
        "allUserId": [1,2,3],       --全部用户id
        "role": {              --角色
        "leader": {        --首领
            "userId": 1,   --用户id
            "sendMailTime": 3562543446       --邮件恢复时间
        },
        "coLeader": {       --副首领
            "2": {
                "userId": 2,
                "sendMailTime": 355435646
            }
        },
        "mayor": {       --警长
            "3": {
                "userId": 3,
                "sendMailTime": 325425646
            }
        }
      }
    }
}
```

### 3.9 AllianceMessage.confirmApplication

#### 3.9.1 接口名称
确认申请

#### 3.9.2 输出参数
```
{
    "userAllianceData": {
        "allianceId": 1,       --联盟id
        "contribution":0
    },
    "alliance":{
      "allianceId": 1,       --联盟id
      "name": "PeakX",       --联盟名字，最小和最大字符数限制要和美术，策划沟通
      "desc": "PeakX Desc",  --联盟描述
      "joinType": 1,         --加入类型：0-直接加入  1-加入需要审核 2-不可加入
      "minLevel": 10,        --最低等级
      "lastMemberLoginTime": 13135454,    --成员最后登录时间
      "createTime": 44464646,             --联盟创建时间
      "allUserId": [1,2,3],       --全部用户id
      "symbol": 1,                --联盟徽章
      "role": {              --角色
        "leader": {        --首领
            "userId": 1,   --用户id
            "sendMailTime": 3562543446       --邮件恢复时间
        },
        "coLeader": {       --副首领
            "2": {
                "userId": 2,
                "sendMailTime": 355435646
            }
        },
        "mayor": {       --警长
            "3": {
                "userId": 3,
                "sendMailTime": 325425646
            }
        }
      },
      "application": {       --申请信息
        "1": {       --用户id
            "userId": 1,
            "info": "ok,cool!",       --申请备注
            "applyTime": 24464864       --申请时间
        }
      },
      "activity": {       --活动
        "trade": {     --联盟订单
            "sequence": {     --订单序列信息
                "sequenceId": 1,
                "sequenceIndex": 0
            },
            "last": {},     --上一周期联盟订单信息，与 current结构相同, current切换到last是在cooldown结束，当有玩家查看或者开启新订单的时候触发
            "current": {     --当前周期联盟订单信息，与 current结构相同
                "cooldown": 4525425,     --cd完成时间戳
                "deadline": 4525425,     --订单截止时间戳
                "order": {     --联盟订单信息
                    "1": {     --对应联盟订单配置id
                        "configId": 1,  --订单池id
                        "donate": {     --捐献记录 userId 对应 贡献捐献数量
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    },
                    "2": {
                        "configId": 2,   --订单池id
                        "donate": {
                            "1": 100
                        },
                        "claim": [1, 2] --已领取奖励用户id
                    }
                }
            }
        }
      },
      "effective":1    --联盟是否有效  1：有效，0：无效
     }    
}
```
