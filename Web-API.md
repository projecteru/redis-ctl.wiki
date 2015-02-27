# 节点 API

以下 API 均可通过 HTTP 方式调用.

若调用后 HTTP 状态码为 200 表示成功; 400 表示参数错误. 有错误时均返回 JSON, 其中 `reason` 字段表示错误原因.

标注返回值为 "无" 的 API, 在成功调用后不会有返回内容.

## 注册节点

URI: /nodes/add

方式: POST Form

参数

* host: 节点地址
* port: 节点端口 (整数)
* mem: 节点最大内存 (整数)

返回

(无)

## 删除节点

URL: /nodes/del

方式: POST Form

参数

* host: 节点地址
* port: 节点端口 (整数)

返回

(无)

## 重连节点

URL: /nodes/fix

方式: POST Form

参数

* host: 节点地址
* port: 节点端口 (整数)

返回

(无)

# 集群 API

## 注册一个空的集群

URI: /cluster/add

方式: POST Form

参数

* descr: 描述

返回

* 集群 ID

## 将一空闲 Redis 节点启动为集群

URI: /cluster/launch

方式: POST Form

参数

* host: 空闲节点的地址
* port: 空闲节点的端口 (整数)
* cluster_id: 集群 ID (可由注册空集群 API 返回, 整数)

返回

(无)

## 将空闲节点加入集群作为主节点

URI: /cluster/join

方式: POST Form

参数

* host: 空闲节点的地址
* port: 空闲节点的端口 (整数)
* cluster_id: 集群 ID (整数)

返回

(无)

## 将空闲节点加入集群作为从节点

URI: /cluster/replicate

方式: POST Form

参数

* master_host: 主节点地址
* master_port: 主节点端口 (整数)
* slave_host: 空闲节点的地址
* slave_port: 空闲节点的端口 (整数)

返回

(无)

## 退出集群

适用于主节点和从节点; 对主节点使用时, 其不能有从节点.

URI: /cluster/quit

方式: POST Form

参数

* host: 节点地址
* port: 节点端口 (整数)
* cluster_id: 集群 ID (整数)

返回

(无)

## 设置集群信息

设置集群的描述信息与代理. 设置代理信息后, 代理即会在下一次轮询中被访问.

URI: /cluster/set_info

参数

* cluster_id: 集群 ID (整数)
* descr: 描述, 可选, 若不传则清除描述
* proxy_host: 集群代理地址
* proxy_port: 集群代理端口 (整数)

## 集群自动发现

URI: /cluster/audodiscover

方式: GET

参数

* host: 节点地址
* port: 节点端口 (整数)

返回

JSON 列表, 所有与该节点同一集群但没有在 Redis-ctl 中注册的节点; 每个节点包含以下信息

* host: 节点地址
* port: 节点端口
* role: 节点角色 ("master" 或 "slave")

## 集群自动组建

指定一个节点, 将该节点以及与该节点同一个集群且已经在 Redis-ctl 注册的其它节点加入到同一个集群中.

URI: /cluster/autojoin

方式: POST Form

参数

* host: 节点地址
* port: 节点端口 (整数)

返回

(无)
