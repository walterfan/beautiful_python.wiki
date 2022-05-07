# asyncio概述

顾名思义，它是一个异步输入输出的代码库，可以通过协程实现异步编程，这样即使在单线程的条件下也可通过协程把 CPU 从无谓的 I/O 等待中解放出来。

这里提到的协程其实挺简单的，它好象一个人在干几件事情，他可以同时干，这就象多线程模式，可是人只有一个头，两只手，很多事情需要保持专注，不能同时做，那么我们可以采用协程的方式。

可以一件事做完再做另外一件，也可以一件事做到一半，在等待别人反馈时去做另外一件事，等反馈来了再回头重新开始之前暂停的事，这种方式就叫做协和。


asyncio provides a set of high-level APIs to:

* run Python coroutines concurrently and have full control over their execution;
* perform network IO and IPC;
* control subprocesses;
* distribute tasks via queues;
* synchronize concurrent code;

Additionally, there are low-level APIs for library and framework developers to:

* create and manage event loops, which provide asynchronous APIs for networking, running subprocesses, handling OS signals, etc;
* implement efficient protocols using transports;
* bridge callback-based libraries and code with async/await syntax.


# asyncio 用法

python 从3.4 版本开始提供了 asyncio 模块, 可以使用协程编写并发的单线程程序。

定义一个函数是异步函数的方法有以下两种，所谓异步函数是指可以中断和暂停的，因为它可能需要花时间处理一些有外部依赖的 I/O 事件

1) 使用 `async def` 语句来定义函数
2) 使用 `@asyncio.coroutine` 来装饰函数

第一种方法创建的函数通常使用 `await <future>` 来等待其完成

asyncio 使用一个 event 循环来调度执行协程，例如:

* asyncio_concurrent.py

```python
import asyncio

async def compute(x, y):
    print("compute {} + {}".format(x, y))
    await asyncio.sleep(1.0)
    return x + y

async def print_sum(x, y):
    result = await compute(x, y)
    print("{} + {} = {}".format(x, y, result))

loop = asyncio.get_event_loop()
loop.run_until_complete(print_sum(1, 2))
loop.close()
```

* 执行结果: print_sum 函数会等待 compute 函数完成

```
# python3 asyncio_concurrent.py
compute 1 + 2
1 + 2 = 3
```

* 例2: asyncio_multi_jobs.py

```python

import asyncio

async def factorial(name, number):
    f = 1
    for i in range(2, number + 1):
        print("Task {} compute factorial({})...".format(name, i))
        await asyncio.sleep(1)
        f *= i
    print("Task {} compute factorial({}) = {}".format(name, number, f))


loop = asyncio.get_event_loop()
loop.run_until_complete(asyncio.gather(
    factorial("A", 2),
    factorial("B", 3),
    factorial("C", 4),
))

```

* 执行结果: A, B, C 是交替执行的，计算量少的先完成

```

# python3 asyncio_multi_jobs.py

Task A compute factorial(2)...
Task B compute factorial(2)...
Task C compute factorial(2)...
Task A compute factorial(2) = 2
Task B compute factorial(3)...
Task C compute factorial(3)...
Task B compute factorial(3) = 6
Task C compute factorial(4)...
Task C compute factorial(4) = 24
```


# 参考资料
* [asyncio](https://docs.python.org/3/library/asyncio.html)
* [asynctest](https://asynctest.readthedocs.io/en/latest/index.html)
