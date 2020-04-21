# dms 整体架构

![dms 架构图](https://user-images.githubusercontent.com/7439290/69144856-4182f700-0b07-11ea-89f5-2c1ff582fb4d.png)

# dms-prosecutor

## 配置文件

配置说明


- [prosecutor]
    - check-period 设置从 elector 上获取 role 的周期，对应 prosecutor 判定服务是否可用的周期
    - reconnect-period 设置重连 radar server 是时间周期
    - service-up-threshold 设置判定 server 可用的判定阈值
    - service-down-threshold 设置判定 server 不可用的判定阈值
- [leader-checklist]
    - 所属 elector 为 leader 时需要检查的 service 列表（moid 信息）
- [follower-checklist]
    - 所属 elector 为 follower 时需要检查的 service 列表（moid 信息）



```sh
# This is an example of prosecutor's config file

[prosecutor]

# rader server host
radar-server-host = 11.11.11.12:2185

# elector request server host
elector-role-service-host = 11.11.11.12:8355

# elector request serve unix domain path
elector-role-service-path = /tmp/dms.elector.sock

log-file = /opt/log/dms/prosecutor.log
log-level = debug

# moids
domain-moid = mooooooo-oooo-oooo-oooo-defaultplatf
machine-room-moid = 31f361da-231f-1as1-a7b7-8hna9j13n89a
group-moid = business-d08384c4-0672-11e8-acef-001e675a2800

# check period
check-period = 2

# radar server reconnect period
reconnect-period = 2

# threshold we thought a service is up
service-up-threshold = 5

# threshold we thought a service is down
service-down-threshold = 10

# mode, as single-point|master-slave|cluster
mode = single-point

# -----

# This section contains all services which will be checked

# when elector is Leader
[leader-checklist]

redis-service-moid = 168815c8-0670-11e8-a595-001e675a2801
mysql-service-moid = 168771d6-0670-11e8-a595-001e675a2802


# when elector is Follower
[follower-checklist]

redis-service-moid = 168815c8-0670-11e8-a595-001e675a2803
mysql-service-moid = 168771d6-0670-11e8-a595-001e675a2804
```



## 主要逻辑

### 和 elector 的交互

1. 获取 elector 的 role
    - 若 role 从非 leader 切换成 leader 则需要重置针对所有服务的状态检查计数器
2. 基于当前 role 调用 checkAllServiceStatus 确认服务状态检查结果（在和 radar 的交互中获取的）
    - 当发现有服务运行状态正常时，什么也不用做
    - 当发现有服务运行状态不正常时
        - 针对 single-point 模式
            - 无需任何后续动作
        - 针对 master-slave 模式
            - 如果当前 role 为 leader 则发送 Abdicate 给 elector ，触发其退位
            - 如果当前 role 为 follower 则无需做任何动作
        - 针对 cluster 模式
            - 当前没有实现任何处理逻辑

### 和 radar 的交互

1. 根据配置文件中给定的 list 设置待检测服务（moid 信息）
    - 先调用 WatchAppStatus ，在其内部回调中会
        - 调用 GetAppStatus
        - 后调用 updateServiceStatus 进行更新（更新内容供 elector 循环逻辑中使用）
    - 调用 getAllServicesStatus（内部调用 GetAppStatus）
