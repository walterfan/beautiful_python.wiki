# Overview

* 约定
  - 文件名 test_xxx.py or xxx_test.py
  - 测试类名 TestXxx
  - 方法名 def test_xxx():
  - 断言: assert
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

# run test case

```
$ pytest testcase.py::TestClass0

$ pytest -s -q test_class.py
```

or 

```
if __name__ == '__main__':
    pytest.main('-s', './test_class.py')
```

* -s: 关闭捕捉,输出信息
* -v: 不在控制台输出信息


# Test Fixture

或翻译成测试夹具，在测试方法之前或之后，为测试方法进行前置的准备或后置的清理工作, 参见 https://docs.pytest.org/en/7.1.x/reference/fixtures.html#fixtures

测试套件:

* setup_module/teardown_module : 在模块的始末执行一次
* setup_fuection/teardown_function : 在每个函数的开始/结束时执行
* setup_class/teardown_class: 在类的开始/结束时执行
* setup_method/teardown_method : 在类的方法的开始/结束时执行
* setup/teardown : 在调用方法的前后执行 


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

# 测试标记

可以用来做测试用例的分级

e.g. pytest -m "L1"

```
import pytest

class Test01:
  @pytest.mark.L1
  def test_one(self):
    x = "this"
        assert "h" in x

  @pytest.mark.L2
  def test_two(self):
    x = "two"
        assert "t" in x

```

# 全局配置文件

pytest.ini

```
[pytest]
addopts = -v --returns 2 --returns-delay 2 -m "L1 or L2"
markers = L1:level_1 test cases # 自定义标签
     L2:level_2 tesecase
```

# 测试报告

```
pytest --html=./report.html
```

# Reference
* https://docs.pytest.org/en/7.1.x/getting-started.html