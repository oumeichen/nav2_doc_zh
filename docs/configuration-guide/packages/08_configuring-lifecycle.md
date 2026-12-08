# 配置 Lifecycle Manager（Configuring Lifecycle Manager）

> 原文：[Configuring Lifecycle Manager](https://docs.nav2.org/configuration/packages/configuring-lifecycle.html)  
> 所属：[Configuration Guide](../index.md)

源码见 [Github](https://github.com/ros-navigation/navigation2/tree/main/nav2_lifecycle_manager)。

Lifecycle Manager 模块以确定性方式处理整个导航栈的 lifecycle 转换状态。它会接收一组有序节点，逐个将其转换到 configure 与 activate 状态以运行栈；随后按相反顺序将栈转换到 finalized 状态。它还会与服务器建立 bond 连接，以确保它们仍在运行；若任一服务器无响应或崩溃，则将所有节点转换下线。

## 参数（Parameters）

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `node_names` | vector\<string\> | N/A | 通过 lifecycle 转换依次启动的节点名称有序列表。 |
| `autostart` | bool | false | 是否在启动时将节点转换到 active 状态。 |
| `bond_timeout` | double | 4.0 | 若服务器无响应，则将该 manager 下所有 lifecycle 节点转换下线的超时时间（秒）。设为 `0` 可禁用。对于全本地节点发现，建议始终大于 0.3 秒。注意：若服务器正常退出，manager 会立即收到通知。 |
| `attempt_respawn_reconnection` | bool | true | 是否尝试重连已下线的服务器（通常是因为 launch 中 `respawn` 设为 `true` 以重建崩溃节点）。默认 `true`，但除非 launch 文件中 `respawn` 设为 true，或 watchdog 系统会在外部拉起服务器，否则不会进行重连。 |
| `bond_respawn_max_duration` | double | 10.0 | 当服务器崩溃或无响应时，lifecycle manager 为安全起见会将所有节点下线。此参数为 manager 尝试与失败服务器重连以恢复并重新激活系统的持续时间。若超过该时间，将停止尝试，需手动解决问题后再手动重新激活。单位：秒。 |
| `introspection_mode` | string | "disabled" | 服务与 action 的内省模式。可选："disabled"、"metadata"、"contents"。 |
| `bond_heartbeat_period` | double | 0.25 | lifecycle node bond 机制的发布周期（/bond 话题）。若小于等于 0.0 则禁用。 |
| `allow_parameter_qos_overrides` | bool | true | 是否允许用参数化值覆盖 QoS 配置。 |

## 示例（Example）

```
lifecycle_manager:
  ros__parameters:
    autostart: true
    node_names: ['controller_server', 'planner_server', 'behavior_server', 'bt_navigator', 'waypoint_follower']
    bond_timeout: 4.0
    attempt_respawn_reconnection: true
    bond_respawn_max_duration: 10.0
    bond_heartbeat_period: 0.25
    introspection_mode: "disabled"

```

---

返回 [Configuration Guide](../index.md)
