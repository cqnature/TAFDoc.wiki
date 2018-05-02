### 1.1 联盟数据库设计
```
{
    "allianceId": 1,       --联盟id
    "name": "PeakX",       --名字
    "joinType": 1,       --加入类型：0-直接加入  1-加入需要审核 2-不可加入
    "minLevel": 10,       --最低等级
    "lastMemberLoginTime": 13135454,       --成员最后登录时间
    "createTime": 44464646,       --联盟创建时间
    "totalContribution": 10000,       --总贡献度
    "allUserId": [],       --全部用户id
    "symbol": {       --联盟徽章
        "iconId": 1,       --图标id
        "iconBg": 1       --图标背景
    },
    "role": {       --角色
        "leader": {       --首领
            "userId": 1,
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
        "trade": {}
    }
}
```