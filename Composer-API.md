# Composer-API

使用Composer的形式调用资产引擎接口, 需先执行 \mon\assets\Asset::instance()->init(array $config = []) 方法。

* $config 默认采用系统自带的 config/config.php文件作为配置，自定义可传入对应配置数组即可。

### 调用方式

1. 使用内置工厂方法执行

```
\mon\assets\Asset::instance()->excute(string $class, string $method, array $params)
```

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| class | 是 | string | 对象名称，包含：Balance，Log，Transform三种 |
| method | 是 | string | 对象对应的方法名称 |
| params | 是 | array | 对象对应的方法的参数 |

成功返回结果集，失败返回false，可通过 \mon\assets\Asset::instance()->getError() 方法获取错误信息

2. 直接调用类方法

```
$class = new \mon\assets\model\Balance();
$class->charge(array $params)
```
成功返回结果集，失败抛出 \mon\assets\AssetException 异常，可捕获后获取对应状态码，及错误信息

### 接口说明

* 可直接使用除 balance.update 外，所有HTTP支持的方法，如HTTP的查询资产接口 balance.info 使用方式如下：

```
$data = \mon\assets\Asset::instance()->excute('balance', 'info', ['uid' => 1, 'names' => []]);
if($data === false){
    var_dump(\mon\assets\Asset::instance()->getError());
}
else{
    var_dump($data);
}
```
* 也可在所有HTTP支持的方法的method后添加上Action, 即可支持调用, 如上述的 balance.update 方法使用方法如下：

```
$params = [
    'uid'   => 1,
    'name'  => 'BTC',
    'amount'=> 1,
    'usable'=> 1,
    'type'  => 1,
];
$data = \mon\assets\Asset::instance()->excute('balance', 'updateAction', $params);
if($data === false){
    var_dump(\mon\assets\Asset::instance()->getError());
}
else{
    var_dump($data);
}
```

#### 资产API

##### 充值增加资产

* class: balance
* method: charge
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| uid | 是 | int | 用户ID |
| name | 是 | string | 更新的资产名称 |
| amount | 是 | int | 数量 |
| usable | 是 | int | 操作资产类型，1：可用；2：冻结 |

* DEMO

```
$params = [
    'uid'   => 1,
    'name'  => 'BTC',
    'amount'=> '5',
    'usable'=> '0'
];
$data = \mon\assets\Asset::instance()->excute('balance', 'charge', $params);
if($data === false){
    var_dump(\mon\assets\Asset::instance()->getError());
}
else{
    var_dump($data);
}
```

* 查询结果

```
{
    "uid":1,
    "name":"BTC",
    "amount":"5",
    "available_after":"3",
    "freeze_after":20,
    "avai lable_before":"3",
    "freeze_before":"15"
}
```

##### 扣费减少资产

* class: balance
* method: deduction
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| uid | 是 | int | 用户ID |
| name | 是 | string | 更新的资产名称 |
| amount | 是 | int | 数量 |
| usable | 是 | int | 操作资产类型，1：可用；2：冻结 |

* DEMO

```
$params = [
    'uid'   => 1,
    'name'  => 'BTC',
    'amount'=> '5',
    'usable'=> '0'
];
$data = \mon\assets\Asset::instance()->excute('balance', 'deduction', $params);
if($data === false){
    var_dump(\mon\assets\Asset::instance()->getError());
}
else{
    var_dump($data);
}
```

* 查询结果

```
{
    "uid":1,
    "name":"BTC",
    "amount":"5",
    "available_after":"3",
    "freeze_after":20,
    "avai lable_before":"3",
    "freeze_before":"15"
}
```

#### 日志API

##### 记录日志

* class: log
* method: record
* params:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| uid | 是 | int | 用户ID |
| name | 是 | string | 资产名称 |
| from | 是 | int | 来源用户ID，0默认为系统 |
| type | 是 | int | 日志分类，最大值为255，1-8为系统内置分类，可查看【状态码】wiki |
| available_before | 是 | int | 变更前可用资产数量 |
| available_num | 是 | int | 变更可用资产数量 |
| available_after | 是 | int | 变更后可用资产数量 |
| freeze_before | 是 | int | 变更前冻结资产数量 |
| freeze_num | 是 | int | 变更冻结资产数量 |
| freeze_after | 是 | int | 变更后冻结资产数量 |
| source | 否 | string | 操作来源 |

* DEMO

```
$params = [
    'uid'                => 1,
    'from'               => 1,
    'type'               => 99,
    'name'               => 'ETH',
    'source'             => 'composer excute',
    'available_before'   => '0',
    'available_num'      => '666',
    'available_after'    => '666',
    'freeze_before'      => '888',
    'freeze_num'         => '0',
    'freeze_after'       => '888',
];
$data = \mon\assets\Asset::instance()->excute('log', 'record', $params);
if($data === false){
    var_dump(\mon\assets\Asset::instance()->getError());
}
else{
    var_dump($data);
}
```

* 查询结果

```
成功返回true， 失败为false
```

