TAF武器防具系统设计
===
@(仕事中)[马克飞象, 设计, 武器, 防具]

[TOC]

## 1. 数据结构设计

### 1.1 武器用户数据
```
{
    "main": {
        "1": {            
            "id": 1,                 --武器实例id
            "configId": 1,           --武器配置id
            "foremanInstanceId": 1,  -- 监工实例id
            "level": 1,              --当前等级
            "skillId":  1,          --技能id，从技能池中选择
            "mainPropertyId": 1,   --主属性id
            "mainRan": 0.8,        --主属性随机值
            "subPropertyId": 1,    --特殊属性id
            "subRan": 0.9          --特殊属性随机值
        },
        ...
    }
}
```

### 1.2 武器配置
```
{
    "initData": {
        "main": {}            --增量变更，初始化为空字典
    },
    "config": {
        "1": {
            "id": 1,          --武器配置id, 对应武器形象
            "grade": 5,       --武器星级
        },
        ...
    },
    "skillPool": {
        "1": [                --星级, 一共6星
            101,102,103       --技能id池，对应equipmentSkill.json里面的技能id
        ],
        ...
    },
    "mainPropertyPool": {
        "1": [          --星级，一共6星
            1,2,3       --主属性id池，对应mainProperty.json里面的id
        ],
        ...
    },
    "subPropertyPool": {
        "1": [          --星级, 一共6星
            1,2,3       --特殊属性id池，对应subProperty.json里面的id
        ],
        ...
    },
    "upgradeCost": { --升级花费
        "1":{ -- 星级
            "1":1, -- 花费id
            "2":2,
        }
     }，
     "upgradeSuccessRate": { --升级成功率
        "1": {
          "successWeights": 100,
          "failureWeights": 0
        }
     }
}
```

### 1.3 防具用户数据
```
{
    "main": {
        "1": {            
            "id": 1,             --防具实例id
            "configId": 1,       --防具配置id
            "foremanInstanceId": 1,  -- 监工实例id
            "level": 1,          --当前等级
            "skillId":  1,       --技能id，从技能池中选择
            "mainPropertyId": 1,   --主属性id
            "mainRan": 0.8,        --主属性随机值
            "subPropertyId": 1,    --特殊属性id
            "subRan": 0.9          --特殊属性随机值
        },
        ...
    }
}
```

### 1.4 防具配置
```
{
    "initData": {
        "main": {}            --增量变更，初始化为空字典
    },
    "config": {
        "1": {
            "id": 1,          --防具配置id, 对应武器形象
            "grade": 5,       --防具星级
        },
        ...
    },
    "skillPool": {
        "1": [                --星级, 一共6星
            101,102,103       --技能id池，对应equipmentSkill.json里面的技能id
        ],
        ...
    },
    "mainPropertyPool": {
        "1": [          --星级，一共6星
            1,2,3       --主属性id池，对应mainProperty.json里面的id
        ],
        ...
    },
    "subPropertyPool": {
        "1": [          --星级, 一共6星
            1,2,3       --特殊属性id池，对应subProperty.json里面的id
        ],
        ...
    }，
    "upgradeCost": { --升级花费
        "1":{ -- 星级
            "1":1, -- 花费id
            "2":2,
        }
     },
     "upgradeSuccessRate": { --升级成功率
        "1": {
          "successWeights": 100,
          "failureWeights": 0
        }
     }
}
```

### 1.5 主属性配置
```
{
    "config": {
        "1" : {
            "id": 1,   --主属性id
            "levels": {
                "1": {           --等级，下一个等级覆盖上一个等级，升级的时候主属性的种类不会变化
                    "level": 1,  --等级
                    "health": {               --加成属性，可选
                        "valueType": "add",   --加成方式
                        "minValue": 100,      --加成最小值
                        "maxValue": 100,      --加成最大值
                    },
                    "damage": {               --加成属性，可选
                        "valueType": "add",   --加成方式
                        "minValue": 100,      --加成最小值
                        "maxValue": 100,      --加成最大值
                    }
                },
                ...
            }
        },
        ...
    }
}
```

### 1.6 特殊属性配置
```
{
    "config": {
        "1" : {
            "id": 1,   --主属性id
            "levels": {  
                "3": {           --属性出现等级，所有等级对应的技能叠加在一起
                    "level": 3,  --等级
                    "health": {               --加成属性
                        "valueType": "add",   --加成方式
                        "minValue": 100,      --加成最小值
                        "maxValue": 100,      --加成最大值
                    }
                },
                "6": {
                    "level": 6,  --等级
                    "damage": {               --加成属性
                        "valueType": "add",   --加成方式
                        "minValue": 100,      --加成最小值
                        "maxValue": 100,      --加成最大值
                    }
                }
                ...
            }
        },
        ...
    }
}
```

## 2.接口设计
### 2.1 Weapon.upgrade

#### 2.1.1 接口名称
升级武器

#### 2.1.2 输入参数
```
{
    "weaponId": 1       --武器id
}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
        "resource": {
            "main": {
                "1" {
                    "count": 100  --金币减少
                }
            }
        },
        "weapon": {
            "main": {
                "1": {
                    "level": 2     --level增加
                }
            }
        }
    }
}
```

### 2.2 Armor.upgrade

#### 2.1.1 接口名称
升级防具

#### 2.1.2 输入参数
```
{
    "armorId": 1       --防具id
}
```

#### 2.1.3 输出参数
```
{
    "changeObject": {
        "resource": {
            "main": {
                "1" {
                    "count": 100  --金币减少
                }
            }
        },
        "armor": {
            "main": {
                "1": {
                    "level": 2     --level增加
                }
            }
        }
    }
}
```

## 3.流程设计

### 3.1 初始化武器

1. 获取入参，配置id，根据配置id从`weapon.json`获取到武器星级。
2. 根据星级从`skillPool`字段中获取对应星级的技能池，按随机逻辑选择一个技能id: `skillId`
3. 根据星级从`mainPropertyPool`字段中获取对应星级的主属性池，按随机逻辑选择一个主属性id: `mainPropertyId`，并随机一个主属性随机值。因为配置中的主属性都是范围值，需要用主属性随机值再次计算确定最终值。比如主属性随机值是0.3，范围值是100~200，那么最终值是130。
4. 根据星级从`subPropertyPool`字段中获取对应星级的特殊属性池，按随机逻辑选择一个特殊属性id: `subPropertyId`, 并随机一个特殊属性随机值。
5. 以上数据加上`level`和`id`和`configId`组成一个武器数据。

### 3.2 初始化防具

和武器类似

### 3.3 主属性和特殊属性升级

主属性升级后，是升级后的等级数值覆盖升级前的等级数值。
特殊属性升级后，是升级后的等级以内的所有数值叠加起来，比如3，6，9，12，15是关键等级。升级到9级以后，3、6、9级的配置叠加起来。3级配置是加300血，6级配置是加300攻，9级配置是加300血，那么9级的最终加成就是加300攻和600血。