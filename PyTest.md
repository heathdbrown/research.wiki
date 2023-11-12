## Parametrized test cases
- Use the `@pytest.mark.parametrize()` decorator
```python
# file: tests/test_roku_api.py
import pytest
from roku.api import to_snake_case


TEST_SNAKE_CASE = [
    #(input_string, expected)
    ("test", "test"),
    ("testTest", "test_test"),
    ("testTEST", "test_test"),
    ("test2Test", "test2_test"),
    ("TestTest", "test_test"),
    ("test-test", "test_test"),
    ("Test-test", "test_test"),
    ("TestTest-test", "test_test_test"),
    ("test-test-test", "test_test_test"),
    ("test-test-test-test", "test_test_test_test")
    # Fails("Testtest-test", "test_test_test")
]


@pytest.mark.parametrize("input_string,expected", TEST_SNAKE_CASE)
def test_to_snake_case(input_string, expected):
    assert to_snake_case(input_string) == expected
``` 

## Mocking Requests
- https://github.com/getsentry/responses#basics