TAF牛仔碎片系统设计
===
@(仕事中)[马克飞象, 设计, 牛仔, 牛仔碎片]

[TOC]

## 1. 数据结构设计

### 1.1 用户数据
```
{
    "main": {
        "1": {            
            "id": 1,             --牛仔碎片id
            "count": 2           --碎片个数
        },
        ...
    }
}
```

### 1.2 配置
```
{
    "initData": {
        "main": {
            "1": {
                "id": 1,
                "count": 2
            },
            ...
        }
    },
    "config": {
        "1": {
            "id": 1,             --牛仔碎片id
            "foremanId": 1,      --牛仔id
            "grade": 1           --通用碎片使用 星级
            "costId": 101        --消耗id，包含碎片个数和金币个数
        },
        ...
    }
}
```

## 2.接口设计
### 2.1 CowboyPiece.compose

#### 2.1.1 接口名称
合成牛仔

#### 2.1.2 输入参数
```
{
    "cowboyPieceId": 1       --牛仔碎片id
}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
        "resource": {
            
        },
        "cowboyPiece": {
            "main": {
                "1": {
                    "count": 0
                }
            }
        },
        "foreman": {
	        "main": {
	        }
        }
    }
}
```