# Overview

* 约定
  - 文件名 test_xxx.py
  - 方法名 def test_xxx():

* Test Steps 测试步骤
  - Arrange
  - Act
  - Assert
  - Cleanup


# Quick Start

```
# content of test_class.py
class TestClass:
    def test_one(self):
        x = "this"
        assert "h" in x

    def test_two(self):
        x = "hello"
        assert hasattr(x, "check")
```

run

```
$ pytest -s -q test_class.py
```

# Test Fixture

或翻译成测试夹具，在测试方法之前或之后，为测试方法进行前置的准备或后置的清理工作, 参见 https://docs.pytest.org/en/7.1.x/reference/fixtures.html#fixtures

```
import pytest


@pytest.fixture
def order():
    return []


@pytest.fixture
def outer(order, inner):
    order.append("outer")


class TestOne:
    @pytest.fixture
    def inner(self, order):
        order.append("one")

    def test_order(self, order, outer):
        assert order == ["one", "outer"]


class TestTwo:
    @pytest.fixture
    def inner(self, order):
        order.append("two")

    def test_order(self, order, outer):
        assert order == ["two", "outer"]
```

# FAQ

## Q. how to capture the output
* use pytest fixture capsys, for example

```
#!/usr/bin/env python3
import pytest


import asyncio
import time

def setup_function(function):
    print(f"setup at {time.strftime('%X')} for ", function)

async def say_after(delay, what):
    await asyncio.sleep(delay)
    print(what)


async def main():

    L = await asyncio.gather(
         say_after(2, "hello"),
         say_after(1, "world")
    )
    print(L)
    assert len(L) == 2
    assert L[0] == L[1] == None


def test_asynio_gather(capsys):

    asyncio.run(main())

    captured = capsys.readouterr()
    assert captured.out == 'world\nhello\n[None, None]\n'
    with capsys.disabled():
        print("output not captured, going directly to sys.stdout")
        print(captured)


```


# Reference
* https://docs.pytest.org/en/7.1.x/getting-started.html