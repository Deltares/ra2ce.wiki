> [!Important]
> Before proceeding with this chapter make sure you checked first our [[installation for contributors|installation-for-contributors]] and our [[design principles|design-principles]]

Tests will be written in the `tests` module, mirroring the file structure of the `ra2ce` module. Each file will have its own test file wrapped in a test class, for instance given the following method in a file named `dummy_calculations.py`:

```python
def function_a_b_addition(a: float, b: float) -> float:
    """
    Given a and b, make the addition of both values.

    Args:
        a (float): First argument.
        b (float): Second argument.

    Returns:
        float: Result of first and second argument's addition.
    """
    if not a or not b:
        raise ValueError("Not all arguments were given.")
    return a + b
```

We will have a test file named `test_dummy_calculations.py` covering as many paradigms as possible:

```python
@pytest.mark.parametrize(
    "a, b",
    [
        pytest.param(None, -1, id="a is not valid"),
        pytest.param(-1, None, id="b is not valid"),
    ],
)
def test_function_a_b_addition_with_invalid_args_raises(a: float, b: float):
    with pytest.raises(ValueError) as exc_err:
        function_a_b_addition(a, b)
    assert str(exc_err.value) == "Not all arguments were given"


def test_function_a_b_addition_returns_expected_value(self):
    # 1. Given
    a = 42
    b = 24

    # 2. When
    c = function_a_b_addition(a, b)

    # 3. Then.
    assert c == 66
```

## Acceptance tests

Our test fixtures are ready to collect and run large models for manual validation. 
To do so, you will have to place your model under our [Deltares SVN Repository](https://repos.deltares.nl/repos/GFS_incubator/branches/ra2ce_test_data).
Our [TeamCity configuration](https://dpcbuild.deltares.nl/buildConfiguration/Ra2ce_Ra2ceContinuousIntegrationBuild_RunExternalTests?mode=builds) will then be able to run the models there located so long as they follow the conventions described in said repository.


