要使用 Game 来实现游戏的逻辑，必须先了解 Game 的生命周期。

> Game 的 API 文档可以在 [这里](https://client-engine-server.leanapp.cn/docs/classes/_game_.game.html) 找到，供您在需要的时候参考。

### 生命周期

1. **创建：** Game 是由 GameManager 管理的，当 GameManager 需要时（例如在有新的 reservation request 而此时已经没有可用的游戏实例时）会创建 Game。
2. **运行：** 创建后，Game 的控制权从 GameManager 移交给 Game 本身。从这个时刻开始，会有玩家陆续加入游戏房间。
（可选的）如果 Game 应用了 `watchRoomFull` 装饰器，那么当游戏房间人满时，Game 会抛出 `AutomaticGameEvent.ROOM_FULL` 事件，标志了「游戏逻辑的开始」。如果 Game 继承自 `AutomaticGame`，这时 `Game#onRoomFull` 方法会被调用。我们将「游戏逻辑开始」之前的阶段称为「等待阶段」，并不是所有的游戏都需要有这一阶段。
3. **销毁：** 当游戏逻辑中调用了 `Game#destroy` 方法，意味着游戏结束，如果游戏结束时需要有一些清理工作，可以在 `destroy` 方法中实现。
（可选的）如果 Game 应用了 `autoDestroy` 装饰器，Game 会自动在所有玩家都离开房间后自动调用 `destroy` 方法。这一措施可以用来解决在某些流程下 `destroy` 方法没有被调用导致的游戏实例变为僵尸实例的问题。
在销毁时 Game 会通过派发 `GameEvent.END` 事件将控制权移交回 GameManager，GameManager 做最后的清理工作，包括断开其 masterClient、将其从管理的游戏列表中删除等。

### 自定义 Game

你可以通过创建一个继承自 Game 的类来创建一个新的游戏。

Game 类有以下的配置项：

- 子类可以通过定义 `playerLimit` 静态属性来配置每局游戏的最大玩家数量。

如果你的游戏逻辑需要等到所有玩家到齐后再开始，我们建议您直接继承 `AutomaticGame` 来开发。这样的话您只需要重写其 `onRoomFull` 加入游戏的逻辑即可，无需关心「等待阶段」用户的变动。

在实现游戏逻辑的过程中，`Game` 类提供下面这些属性与方法来简化常见需求的实现：

- `room` 属性：游戏对应的房间，这是一个 Play SDK 中的 Room 实例。
- `masterClient` 属性：游戏对应的 masterClient，这是一个 Play SDK 中的 Play 实例。
- `players` 属性：不包含 masterClient 的玩家列表。
- `availableSeatCount` 属性：空位数量。
- `broadcast()` 方法：向所有玩家广播自定义事件。

作为游戏的服务端，Game 还会需要监听所有用户发送的自定义消息并做出对应的反馈，因此特别针对玩家的自定义事件处理需求， `Game` 类还提供了：

- `getStream()` 方法：获取玩家发送的自定义事件的流，这是一个 `rxjs` 中的 `Observable` 对象。您可以参阅 http://reactivex.io/rxjs 了解更多 `Observable` 的适用场景与用法。你还可以指定事件类型、发送事件的玩家以及超时时间。
- `takeFirst()` 方法：获取玩家发送的指定条件的从现在开始算的第一条自定义事件的流。
- `forwardToTheRests()` 方法：将一个用户发送的自定义事件转发给其他用户。这个方法还提供了一个可选的 `transform` 参数来对这个自定义事件进行变形。

