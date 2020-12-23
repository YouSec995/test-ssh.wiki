# Context包的用途
Go 语言中的 context.Context 的主要作用还是在多个 Goroutine 组成的树中同步取消信号以减少对资源的消耗和占用，虽然它也有传值的功能，但是这个功能我们还是很少用到。

在真正使用传值的功能时我们也应该非常谨慎，使用 context.Context 进行传递参数请求的所有参数一种非常差的设计，比较常见的使用场景是传递请求对应用户的认证令牌以及用于进行分布式追踪的请求 ID。
### context接口
context是一个接口，主要包含以下4个方法

Deadline
返回当前context任务被取消的时间，没有设定返回ok返回false
Done
当绑定当前的context任务被取消时，将返回一个关闭的channel
Err
Done返回的channel没有关闭，返回nil；
Done返回的channel已经关闭，返回非空值表示任务结束的原因；
context被取消，返回Canceled。
context超时，DeadlineExceeded
Value

# client如何实现长连接
RESTFUL请求大部分都可以用短连接，即三次握手建立链接，交换数据完成后，释放掉的链接，短链接不会长时间占用端口号，实际项目中还会用到另一种，长链接，比如客户端发送RESTFUL请求，需要监测某一资源变化情况，服务端提供watch机制，在资源有变化时通知client端。
和短链接基本一样，只需要**循环读取server端返回的response**即可。