>GameManager 的 API 文档可以在 [这里](https://client-engine-server.leanapp.cn/docs/classes/_game_manager_.gamemanager.html) 找到，供您在需要的时候参考。

`GameManager` 负责 `Game` 的管理、为玩家分配 `Game`。项目内置的 `GameManager` 类是一个功能完整的实现，它维护了下面几个属性：

- `games`：所有正在运行的游戏列表。
- `availableGames`：有空位的游戏列表；

这些状态可以通过 `GameManager#getStatus()` 方法获取到。为了方便观察 `GameManager` 的状态，项目框架开放了 `/admin/status` API 来获取最新的状态（需要使用 `admin` 用户 + MASTER_KEY 登录才能访问）。

`GameManager` 主要提供的能力是：获得一个可用的 `Game`，如果当前没有可用的 `Game`，创建一个新的。

此外，GameManager 还会维护 Game 的状态，包括：
- 为请求 `Game` 的玩家保留位置一段时间，如果超时该位置会被释放。这个时间可以通过实例化 `GameManager` 时指定的 `reservationHoldTime` 参数配置。
- 在 `Game` 结束时，销毁对应的 `masterClient`，然后从正在运行的游戏列表中移除该游戏。


