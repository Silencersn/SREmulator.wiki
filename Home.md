# Welcome to the SREmulator wiki!

# CLI

## Usage
<pre>
USAGE:
    sremulator.cli.exe <<a href="#commands">COMMAND</a>> [<a href="#options">OPTIONS</a>]
</pre>

## Commands
<pre>
COMMANDS:
    <a href="#result-statistics">result-statistics</a>                   统计所有抽取结果
    <a href="#achieve-average-warps">achieve-average-warps</a>               计算实现目标所需抽数
    <a href="#achieve-chance">achieve-chance</a>                      计算实现目标的可能性
    <a href="#help">help</a>                                显示该帮助
</pre>

### result-statistics
统计所有抽取结果

### achieve-average-warps
计算实现目标所需抽数

### achieve-chance
计算实现目标的可能性

### help
统计所有抽取结果


## Options
<pre>
OPTIONS:
    # 通用
    --<a href="#output">output</a>                            导出命令结果（.csv 或 .txt）
    --<a href="#no-rewards">no-rewards</a>                        不计算抽卡副产物
    --<a href="#help">help</a>                              显示该帮助
    --<a href="#language">language</a> &lt;name&gt;                   更改语言（目前仅支持 zh-Hans, en-US）

    --<a href="#star-rail-pass">star-rail-pass</a> &lt;count&gt;            设置星轨通票数量（下限为 0）
    --<a href="#star-rail-special-pass">star-rail-special-pass</a> &lt;count&gt;    设置星轨专票数量（下限为 0）
    --<a href="#undying-starlight">undying-starlight</a> &lt;count&gt;         设置未熄的星芒数量（下限为 0）
    --<a href="#stellar-jade">stellar-jade</a> &lt;count&gt;              设置星琼数量（下限为 0）
    --<a href="#oneiric-shard">oneiric-shard</a> &lt;count&gt;             设置古老梦华数量（下限为 0）
    --<a href="#unlimited-resources">unlimited-resources</a>               设置为拥有无限抽卡资源

    --<a href="#eidolon">eidolon</a> &lt;name&gt; &lt;count&gt;            设置角色星魂（上限为 6，下限为 -1）
    --<a href="#days">days</a> &lt;count&gt;                      设置在多少天后抽卡（计算通过每日任务、小月卡、深渊、每月商店获得的抽卡资源）
    --<a href="#express-supply-pass">express-supply-pass</a>               设置有小月卡（影响日常星琼计算）
    --<a href="#equilibrium-level">equilibrium-level</a>                 设置均衡等级

    --<a href="#new-warp">new-warp</a> &lt;type&gt;                   添加新的目标卡池类型（参见 WARP-TYPES）

    --<a href="#warp-name">warp-name</a> &lt;name&gt;                  设置具体要抽取的卡池（参见 WARP-NAMES）（对UP角色/光锥池有效）
    --<a href="#custom-warp">custom-warp</a> &lt;5&gt; &lt;41&gt; &lt;42&gt; &lt;43&gt;    设置自定义卡池的UP对象
    --<a href="#warp-version">warp-version</a> &lt;major&gt; &lt;minor&gt;      设置卡池所在的版本（影响可抽取到的四星对象）

    --<a href="#counter5">counter5</a> &lt;count&gt;                  设置已多少抽未出5星
    --<a href="#guarantee5">guarantee5</a>                        设置为有5星大保底
    --<a href="#counter4">counter4</a> &lt;count&gt;                  设置已多少抽未出4星
    --<a href="#guarantee4">guarantee4</a>                        设置为有4星大保底
    --<a href="#counter5character">counter5character</a> &lt;count&gt;         设置已多少抽未出5星角色
    --<a href="#counter5lightcone">counter5lightcone</a> &lt;count&gt;         设置已多少抽未出5星光锥
    --<a href="#counter4character">counter4character</a> &lt;count&gt;         设置已多少抽未出4星角色
    --<a href="#counter4lightcone">counter4lightcone</a> &lt;count&gt;         设置已多少抽未出4星光锥


    # result-statistics
    --<a href="#export">export</a>                            导出抽卡结果
    --<a href="#pause">pause</a>                             每次抽取后暂停（按任意键继续）
    --<a href="#return">return</a>                            前一次的抽取结果显示将被后一次的抽取结果覆盖
    --<a href="#silent">silent</a>                            不显示每抽获取的物品


    # achieve-average-warps / achieve-chance
    --<a href="#target">target</a> &lt;name&gt; &lt;count&gt;             设置目标及其数量（参见 TARGET-NAMES）
    --<a href="#attempts">attempts</a> &lt;count&gt;                  设置计算抽数或可能性时的尝试次数 


    # 已过时 / 已移除
    --<a href="#character-event-warp">character-event-warp</a>              【已移除】设置卡池类型为角色活动跃迁（UP角色池）
    --<a href="#light-cone-event-warp">light-cone-event-warp</a>             【已移除】设置卡池类型为光锥活动跃迁（UP光锥池）
    --<a href="#stellar-warp">stellar-warp</a>                      【已移除】设置卡池类型为群星跃迁（常驻池）
    --<a href="#departure-warp">departure-warp</a>                    【已移除】设置卡池类型为始发跃迁（新手池）
    --<a href="#target-count5">target-count5</a> &lt;count&gt;             【已移除】设置目标5星数量（限定池中表示UP5星角色，普池中表示特定5星角色）
    --<a href="#target-count4">target-count4</a> &lt;count&gt;             【已移除】设置目标4星数量（限定池中表示特定UP4星角色，普池中表示特定4星角色）
</pre>

### --output
导出命令结果（.csv 或 .txt）
 - 对于 `result-statistics`，导出每个对象的数量及占比
 - 对于 `achieve-average-warps`，导出所有目标与平均抽数
 - 对于 `achieve-chance`，导出所有目标与概率
 
`v1.1: 添加`
```
sremulator.cli.exe result-statistics --new-warp character --warp-name seele --star-rail-special-pass 180 --output
```


### --no-rewards
不计算抽卡副产物，一定程度上提高计算效率（对于 `achieve-average-warps` 强制开启）

`v1.1: 添加`
```
sremulator.cli.exe result-statistics ... --no-rewards
```


### --help
显示该帮助

`v1.0: 添加`
```
sremulator.cli.exe --help
```


### --language
更改语言（目前仅支持 zh-Hans, en-US）

`v1.0: 添加`
```
sremulator.cli.exe ... --language zh-hans ...
```


### --star-rail-pass
设置星轨通票数量（下限为 0）

`v1.0: 添加`
```
sremulator.cli.exe ... --star-rail-pass 180 ...
```


### --star-rail-special-pass
设置星轨专票数量（下限为 0）

`v1.0: 添加`
```
sremulator.cli.exe ... --star-rail-special-pass 180 ...
```


### --undying-starlight
设置未熄的星芒数量（下限为 0）

`v1.0: 添加`
```
sremulator.cli.exe ... --undying-starlight 200 ...
```


### --stellar-jade
设置星琼数量（下限为 0）

`v1.0: 添加`
```
sremulator.cli.exe ... --stellar-jade 1600 ...
```


### --oneiric-shard
设置古老梦华数量（下限为 0）

`v1.0: 添加`
```
sremulator.cli.exe ... --oneiric-shard 6480 ...
```


### --unlimited-resources
设置为拥有无限抽卡资源

`v1.1: 添加`
```
sremulator.cli.exe ... --unlimited-resources ...
```


### --eidolon
设置角色星魂（上限为 6，下限为 -1）

`v1.1: 添加`
```
sremulator.cli.exe ... --eidolon tingyun 6 ...
```


### --days
设置在多少天后抽卡（计算通过每日任务、小月卡、深渊、每月商店获得的抽卡资源）

`v1.1: 添加`
```
sremulator.cli.exe ... --days 42 ...
```


### --express-supply-pass
设置有小月卡（影响日常星琼计算）

`v1.1: 添加`
```
sremulator.cli.exe ... --express-supply-pass ...
```


### --equilibrium-level
设置均衡等级，默认为 `6`

`v1.1: 添加`
```
sremulator.cli.exe ... --equilibrium-level 6 ...
```


### --new-warp
添加新的目标卡池类型
 - 角色UP池：`character-event-warp` 或 `character`
 - 光锥UP池：`light-cone-event-warp` 或 `light-cone` 或 `lightcone`
 - 常驻池：`stellar-warp` 或 `stellar`
 - 新手池：`departure-warp` 或 `departure`

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp character ...
```


### --warp-name
设置具体要抽取的卡池（参见 WARP-NAMES）（对UP角色/光锥池有效），该选项可重复使用，以添加多个卡池

`v1.0: 添加`
```
sremulator.cli.exe ... --new-warp character --warp-name seele ...
```


### --custom-warp
设置自定义卡池的UP对象，仅对UP池有效

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp character --custom-warp seele misha jialahe moze --warp-version 2 7 ...
```


### --warp-version
设置卡池所在的版本（影响可抽取到的四星对象）

`v1.0: 添加`
```
sremulator.cli.exe ... --new-warp character --warp-name seele --warp-version 1 4 ...
```


### --counter5
设置已多少抽未出5星（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.0: 添加`
```
sremulator.cli.exe ... --new-warp character ... --counter5 74 ...
```


### --guarantee5
设置为有5星大保底（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.0: 添加`
```
sremulator.cli.exe ... --new-warp character ... --guarantee5 ...
```


### --counter4
设置已多少抽未出4星（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp character ... --counter4 9 ...
```


### --guarantee4
设置为有4星大保底（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp character ... --guarantee4 ...
```


### --counter5character
设置已多少抽未出5星角色（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp stellar ... --counter5character 100 ...
```


### --counter5lightcone
设置已多少抽未出5星光锥（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp stellar ... --counter5lightcone 100 ...
```


### --counter4character
设置已多少抽未出4星角色（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp character ... --counter4character 20 ...
```


### --counter4lightcone
设置已多少抽未出4星光锥（对于同一类型的卡池，只在第一次 `--new-warp` 后设置的才生效）

`v1.1: 添加`
```
sremulator.cli.exe ... --new-warp character ... --counter4lightcone 20 ...
```


### --export
导出抽卡结果，仅对 `result-statistics` 生效

`v1.1: 添加`
```
sremulator.cli.exe result-statistics ... --export
```

### --pause
每次抽取后暂停（按任意键继续），仅对 `result-statistics` 生效

`v1.0: 添加`
```
sremulator.cli.exe result-statistics ... --pause
```


### --return
前一次的抽取结果显示将被后一次的抽取结果覆盖，仅对 `result-statistics` 生效

`v1.0: 添加`
```
sremulator.cli.exe result-statistics ... --return
```


### --silent
不显示每抽获取的物品，仅对 `result-statistics` 生效

`v1.0: 添加`
```
sremulator.cli.exe result-statistics ... --silent
```


### --target
设置目标及其数量（参见 TARGET-NAMES），可重复添加

`v1.1: 添加`
```
sremulator.cli.exe ... --target seele 7 --target yuyesezhong 5 ...
```


### --attempts
设置计算抽数或可能性时的尝试次数，默认为 10000

`v1.0: 添加`
```
sremulator.cli.exe result-statistics ... --attempts 100000
```


### --character-event-warp
设置卡池类型为角色活动跃迁（UP角色池）

`v1.0: 添加`
`v1.1: 移除`
```
sremulator.exe result-statistics ... --character-event-warp ...
```


### --light-cone-event-warp
设置卡池类型为光锥活动跃迁（UP光锥池）

`v1.0: 添加`
`v1.1: 移除`
```
sremulator.exe result-statistics ... --light-cone-event-warp ...
```


### --stellar-warp
设置卡池类型为群星跃迁（常驻池）

`v1.0: 添加`
`v1.1: 移除`
```
sremulator.exe result-statistics ... --stellar-warp ...
```


### --departure-warp
设置卡池类型为始发跃迁（新手池）

`v1.0: 添加`
`v1.1: 移除`
```
sremulator.exe result-statistics ... --departure-warp ...
```


### --target-count5
设置目标5星数量（限定池中表示UP5星角色，普池中表示特定5星角色）

`v1.0: 添加`
`v1.1: 移除`
```
sremulator.exe result-statistics ... --target-count5 7 ...
```


### --target-count4
设置目标4星数量（限定池中表示特定UP4星角色，普池中表示特定4星角色）

`v1.0: 添加`
`v1.1: 移除`
```
sremulator.exe result-statistics ... --target-count4 7 ...
```


