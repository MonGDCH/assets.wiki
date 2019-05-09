# HTTP-API

使用HTTP的形式调用资产引擎接口，统一使用POST方式发起请求。

### 请求内容

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| method | 是 | string | 请求类方法 |
| params | 是 | array | 请求类方法对应参数 |
| id | 是 | int | 随机整数，用于保证请求的不确定性 |

### 响应内容

|参数名|类型|说明|
|:-----  |:-----|----- |
| code | int | 响应状态码，0：成功; 其他：失败  |
| msg | string | 描述信息  |
| data | array | 响应的数据  |

### 接口说明

#### 资产API

##### 查询资产

* method: balance.info
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| names | 是 | array | 查询的资产类型，空则查询所有 |
| uid | 是 | int | 用户ID |

* Demo：
```
{
    uid: 1,
    names: []
}
```

* 查询结果：
```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "ETH": {
            "available": "0",
            "freeze": "1"
        }
    }
}
```

##### 更新资产

* method: balance.update
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| name | 是 | string | 更新的资产名称 |
| uid | 是 | int | 用户ID |
| amount | 是 | int | 数量 |
| usable | 是 | int | 操作资产类型，1：可用；2：冻结 |
| type | 是 | int | 操作类型，1：增加；2：减少 |
| source | 否 | string | 操作来源 |

* Demo：
```
{
    'uid': 1,
    'name': 'BTC',
    'amount': 1,
    'usable': 1,
    'type': 1,
}
```

* 查询结果：
```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "uid": "1",
        "name": "BTC",
        "available": 1,
        "freeze": 0
    }
}
```

##### 可用资产与冻结资产转换

* method: balance.shift
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| name | 是 | string | 更新的资产名称 |
| uid | 是 | int | 用户ID |
| amount | 是 | int | 数量 |
| usable | 是 | int | 操作资产类型，1：可用；2：冻结 |
| source | 否 | string | 操作来源 |

* Demo：
```
{
    'uid': 1,
    'name': 'BTC',
    'amount': 1,
    'usable': 1,
    'source': 'test'
}
```

* 查询结果：
```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "uid": "1",
        "name": "BTC",
        "amount": "1",
        "available": 5,
        "freeze": 10
    }
}
```

#### 转换资产API

##### 资产兑换

* method: transform.conver
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| uid | 是 | int | 用户ID |
| from_name | 是 | string | 来源的资产名称 |
| from_amount | 是 | int | 来源数量 |
| from_usable | 是 | int | 来源资产类型，1：可用；2：冻结 |
| to_name | 是 | string | 兑换的资产名称 |
| to_amount | 是 | int | 兑换数量 |
| to_usable | 是 | int | 兑换资产类型，1：可用；2：冻结 |
| source | 否 | string | 操作来源 |

* Demo：
```
{
    'uid': 1,
    'from_name': 'BTC',
    'from_amount': 1,
    'from_type': 1,
    'to_name': 'ETH',
    'to_amount': 3,
    'to_type': 1,
    'source': 'demo'
}
```

* 查询结果：
```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "BTC": {
            "available": 4,
            "freeze": "10"
        },
        "ETH": {
            "available": 3,
            "freeze": "1"
        }
    }
}
```

##### 资产转账

* method: transform.transfer
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| from_id | 是 | int | 来源用户ID |
| to_id | 是 | int | 目标用户ID |
| from_name | 是 | string | 来源的资产名称 |
| from_amount | 是 | int | 来源数量 |
| from_usable | 是 | int | 来源资产类型，1：可用；2：冻结 |
| to_name | 是 | string | 目标的资产名称 |
| to_amount | 是 | int | 目标数量 |
| to_usable | 是 | int | 目标资产类型，1：可用；2：冻结 |
| source | 否 | string | 操作来源 |

* Demo：
```
{
    'from_id': 1,
    'from_name': 'BTC',
    'from_amount': 1,
    'from_type': 1,
    'from_to': 2,
    'to_name': 'ETH',
    'to_amount': 1,
    'to_type': 1,
    'source': 'demo'
}
```

* 查询结果：
```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "from_user": {
            "BTC": {
                "uid": "1",
                "available": 3,
                "freeze": "10"
            }
        },
        "to_user": {
            "ETH": {
                "uid": "2",
                "available": "1",
                "freeze": 0
            }
        }
    }
}
```

#### 日志API

##### 查询资产

* method: log.history
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| uid | 是 | int | 用户ID |
| name | 否 | string | 资产名称 |
| source | 否 | string | 操作来源 |
| from | 否 | int | 来源用户ID，系统操作，默认为0 |
| type | 否 | int | 日志类型，详细请查看状态码wiki页面 |
| start_time | 否 | int | 开始时间戳 |
| end_time | 否 | int | 结束时间戳 |
| offset | 否 | int | 数据库查询偏移值 |
| limit | 否 | int | 数据库查询记录数 |

* Demo：
```
{
    uid: 1
}
```

* 查询结果：
```
{
    "code": 0,
    "msg": "ok",
    "data": {
        "uid": "1",
        "offset": 0,
        "limit": 1,
        "data": [
            {
                "id": "1",
                "uid": "1",
                "from": "0",
                "type": "1",
                "name": "ETH",
                "source": "",
                "available_before": "0",
                "available_num": "1",
                "available_after": "1",
                "freeze_before": "0",
                "freeze_num": "0",
                "freeze_after": "0",
                "create_time": "1557130218"
            }
        ],
        "total": "1"
    }
}
```