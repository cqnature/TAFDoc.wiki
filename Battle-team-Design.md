TAF战斗队伍数据设计
===
@(仕事中)[马克飞象, 设计, 联盟]

[TOC]

## 1. 数据结构设计
### 1.1 数据库设计
```
{
	"config": {
        "pve": { -- pve
            "count": 5 -- 可携带个数上限
        },
        "league": { -- 联赛
            "count": 3 -- 上限
        },
        "trial": { -- 试炼 名字暂定
            "count": 10
        },
        "cupRank": { -- 总榜
            "count": 3
        }
    },
}
```

### 1.2 用户数据
```
{
        "pve": [ -- 放入牛仔实例id
            1,
            2,
            3
        ],
        "league": [
            1,
            2,
            3
        ],
        "trial": [
            1,
            2,
            3
        ],
        "cupRank": [
            1,
            2,
            3
        ]
}
```

### 1.3 配置
```
{
    "config": {
        "pve": {
            "count": 5
        },
        "league": {
            "count": 3
        },
        "trial": {
            "count": 10
        },
        "cupRank": {
            "count": 3
        }
    },
    "initData": {
        "pve": [
            1,
            2,
            3
        ],
        "league": [
            1,
            2,
            3
        ],
        "trial": [
            1,
            2,
            3
        ],
        "cupRank": [
            1,
            2,
            3
        ]
    }
}
```

## 2.接口设计
### 2.1 BattlePrepare.uploadBattleTeam

#### 2.1.1 接口名称
上传战斗队伍数据信息
####服务不用判断个数上限 客户端会实际判断携带上限 也不用判断 实例id是否存在牛仔。 为了避免吃牛仔的时候要加可以吃战中的牛仔。

#### 2.1.2 输入参数
```
{
    "mode": pve/league/cupRank/trial
    "teams": "[1,2,3]" //压缩过的json 
}
```

#### 2.1.3 输出参数
```
{
    无
}
```
