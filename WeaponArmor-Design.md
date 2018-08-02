TAF武器防具系统设计
===
@(仕事中)[马克飞象, 设计, 武器防具]

[TOC]

## 1. 数据结构设计

### 1.1 武器用户数据

```
{
    "maxId": 0,                --实例id自增值
    "main": {
        "1": {
            "id": 1,                            --武器id
            "configId": 1,                      --武器配置id
            "foremanInstanceId": 1,             --武器所属牛仔实例id
            "grade": 3,                         --武器当前星级
            "level": 1,                         --武器当前等级
            "exp": 0                            --武器当前经验 
        },
        ...
    }
}
```

### 1.2 武器配置
```
{
    "initData" : {                              --初始化数据
        "maxId": 0,                --实例id自增值
        "main": {
            "1": {
                "id": 1,                            --武器id
                "configId": 1,                      --武器配置id
                "foremanInstanceId": 1,             --武器所属牛仔实例id
                "grade": 3,                         --武器当前星级
                "level": 1,                         --武器当前等级
                "exp": 0                            --武器当前经验
            },
            ...
        }
    },
    "config": {
        "1": {
            "id": 1,                            --武器id
            "defaultGrade": 1,                  --武器默认星级
            "skillId": 2001                     --技能id，可选项
        },
        ...
    },
    "growthConfig": {
        "optionalCount": 10,                    --材料最大选中个数
        "maxGrade": 6,                          --最大星级
        "gradeConfig": {
            "1": {                              --星级
                "maxLevel": 20,                 --最大等级
            },
            ...
        },
        "upgradeGradeConfig": {
            "1": {
                "grade": 1,                   --升星前的星级
                "costId": 22101               --升星需要的花费id
            },
            ...
        },
        "upgradeLevelConfig": {
            "1": {
                "grade": 1,                   --星级
                "levels": {
                    "1": {
                        "costId": 20001       --等级升级的花费id
                    },
                    ...
                }
            },
            ...
        },
        "consumeWeaponConfig": {
            "1": {
                "grade": 1,                    --养成的武器星级
                "costId": "21001"              --消耗武器需要的花费id
            },
            ... 
        },
        "consumeFoodConfig": {
            "1": {
                "grade": 1,                    --养成的武器星级
                "foods": {
                    "1": {
                        "costId": "22001"      --消耗food需要的花费id
                    }
                }
            },
            ... 
        },
        "upgradeExpConfig": {
            "1": {
                "grade": 1,                    --武器星级
                "levels": {
                    "1": {                     --等级
                        "exp": 420,            --经验值
                    },
                    ...
                }
            },
            ...
        },
        "provideExpConfig": {
            "1": {
                "grade": 1,                    --武器星级
                "levels": {
                    "1": {                     --等级
                        "exp": 420,            --经验值
                    },
                    ...
                }
            },
            ...
        },
        "attributeConfig": {
            "1" : {                            --武器id
                "configId": 1,                 --武器id
                "grades": {
                    "1": {
                        "grade": 1,            --武器星级
                        "levels": {            --星级中的等级
                            "1": {             --等级
                                "damage": {         --攻击力
                                    "valueType": "multiply",    --加成方式 multiply/add
                                    "value": 0.3                --加成值
                                },
                                "health": {         --血量
                                    "valueType": "multiply",    --加成方式 multiply/add
                                    "value": 0.3                --加成值
                                }
                            },
                            ...
                        }
                    },
                    ...
                }
            },
            ...
        }
    }
}
```

### 1.3 防具用户数据

```
{
    "maxId": 0,                --实例id自增值
    "main": {
        "1": {
            "id": 1,                            --防具id
            "configId": 1,                      --防具配置id
            "foremanInstanceId": 1,             --防具所属牛仔实例id
            "grade": 3,                         --防具当前星级
            "level": 1,                         --防具当前等级
            "exp": 0                            --防具当前经验 
        },
        ...
    }
}
```

### 1.4 防具配置
```
{
    "initData" : {                              --初始化数据
        "maxId": 0,                --实例id自增值
        "main": {
            "1": {
                "id": 1,                            --防具id
                "configId": 1,                      --防具配置id
                "foremanInstanceId": 1,             --防具所属牛仔实例id
                "grade": 3,                         --防具当前星级
                "level": 1,                         --防具当前等级
                "exp": 0                            --防具当前经验
            },
            ...
        }
    },
    "config": {
        "1": {
            "id": 1,                            --防具id
            "defaultGrade": 1,                  --防具默认星级
            "skillId": 2001                     --技能id，可选项
        },
        ...
    },
    "growthConfig": {
        "optionalCount": 10,                    --材料最大选中个数
        "maxGrade": 6,                          --最大星级
        "gradeConfig": {
            "1": {                              --星级
                "maxLevel": 20,                 --最大等级
            },
            ...
        },
        "upgradeGradeConfig": {
            "1": {
                "grade": 1,                   --升星前的星级
                "costId": 22101               --升星需要的花费id
            },
            ...
        },
        "upgradeLevelConfig": {
            "1": {
                "grade": 1,                   --星级
                "levels": {
                    "1": {
                        "costId": 20001       --等级升级的花费id
                    },
                    ...
                }
            },
            ...
        },
        "consumeWeaponConfig": {
            "1": {
                "grade": 1,                    --养成的防具星级
                "costId": "21001"              --消耗武器需要的花费id
            },
            ... 
        },
        "consumeFoodConfig": {
            "1": {
                "grade": 1,                    --养成的防具星级
                "foods": {
                    "1": {
                        "costId": "22001"      --消耗food需要的花费id
                    }
                }
            },
            ... 
        },
        "upgradeExpConfig": {
            "1": {
                "grade": 1,                    --防具星级
                "levels": {
                    "1": {                     --等级
                        "exp": 420,            --经验值
                    },
                    ...
                }
            },
            ...
        },
        "provideExpConfig": {
            "1": {
                "grade": 1,                    --防具星级
                "levels": {
                    "1": {                     --等级
                        "exp": 420,            --经验值
                    },
                    ...
                }
            },
            ...
        },
        "attributeConfig": {
            "1" : {                            --防具id
                "configId": 1,                 --防具id
                "grades": {
                    "1": {
                        "grade": 1,            --防具星级
                        "levels": {            --星级中的等级
                            "1": {             --等级
                                "damage": {         --攻击力
                                    "valueType": "multiply",    --加成方式 multiply/add
                                    "value": 0.3                --加成值
                                },
                                "health": {         --血量
                                    "valueType": "multiply",    --加成方式 multiply/add
                                    "value": 0.3                --加成值
                                }
                            },
                            ...
                        }
                    },
                    ...
                }
            },
            ...
        }
    }
}
```

## 2. 接口设计

### 2.1 Weapon.upgradeGrade

#### 2.1.1 接口名称
武器升级星级

#### 2.1.2 输入参数
```
{
    "weaponId": 1     --武器实例id
}
```

#### 2.1.3 输出参数

```
{
    "changeObject": {
        "resource": {
        },
        "food": {
        },
        "weapon": {
        }
    }
}
```

### 2.2 Weapon.upgradeLevel
原来的Weapon.Upgrade接口

#### 2.2.1 接口名称
武器升级等级

#### 2.2.2 输入参数
```
{
    "weaponId": 1     --武器实例id
    "consumeWeapons": "[1,2,3]"   --消耗的武器JSON STRING
}
```

#### 2.2.3 输出参数

```
{
    "changeObject": {
        "resource": {
        },
        "weapon": {
        }
    }
}
```

### 2.3 Armor.upgradeGrade

#### 2.3.1 接口名称
防具升级星级

#### 2.3.2 输入参数
```
{
    "armorId": 1     --防具实例id
}
```

#### 2.3.3 输出参数

```
{
    "changeObject": {
        "resource": {
        },
        "food": {
        },
        "armor": {
        }
    }
}
```

### 2.2 Armor.upgradeLevel
原来的Armor.Upgrade接口

#### 2.2.1 接口名称
防具升级等级

#### 2.2.2 输入参数
```
{
    "armorId": 1     --防具实例id
    "consumeArmors": "[1,2,3]"   --消耗的防具JSON STRING
}
```

#### 2.2.3 输出参数

```
{
    "changeObject": {
        "resource": {
        },
        "armor": {
        }
    }
}
```