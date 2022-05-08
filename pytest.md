# Overview

* 约定
  - 文件名 test_xxx.py
  - 方法名 def test_xxx():

* Test Steps 测试步骤
  - Arrange
  - Act
  - Assert
  - Cleanup


* pytest discovers all tests following its Conventions for Python test discovery, so it finds both test_ prefixed functions. There is no need to subclass anything, but make sure to prefix your class with Test otherwise the class will be skipped. We can simply run the module by passing its filename:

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