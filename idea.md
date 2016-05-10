mesos提供了运行有状态服务的支持，所以具备了在上面跑redis这种需要在外部存储数据的服务的可能性。

由于redis比memcache对framework的要求更高，所以整个设计时以redis的需求为准。

1、scheduler:
cluster nodes需要存储在zk中。对于redis，需要负责维护redis shard和数据迁移。
2、executor:
executor负责启动、停止redis, memcached，尽量让executor比较易于扩展以支持其它backend

