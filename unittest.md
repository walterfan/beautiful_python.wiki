# steps
* write a test class extended from unittest.TestCase
* write setUp() and tearDown() for preparing testing and clean testing
* write test_xxx method to test your code
* use assertTrue, assertEqual to check the check points

# example

```
import unittest

class TestStringMethods(unittest.TestCase):

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')

    def test_isupper(self):
        self.assertTrue('FOO'.isupper())
        self.assertFalse('Foo'.isupper())

    def test_split(self):
        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])
        # check that s.split fails when the separator is not a string
        with self.assertRaises(TypeError):
            s.split(2)

if __name__ == '__main__':
    unittest.main()

```

command line:

```
python -m unittest test_module.TestClass.test_method
```

# reference
* https://docs.python.org/3/library/unittest.html