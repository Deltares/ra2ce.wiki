> [!Important]
> Before proceeding with this chapter make sure you checked first our [[installation for contributors|installation-for-contributors]] and our [[design principles|design-principles]]

Please, write documentation on each "public" class or method you create using `google docstrings` formatting, for example:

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
```

In addition, we encourage you to extend our current documentation and examples to better describe the functionality you added.

To locally validate your documentation changes, simply run `pixi run -e docs build-docs`, 
you may then navigate to `docs\build\html` and open the `index.html` file in your preferred internet browser.

If you prefer working with a conda environment, run `sphinx-build -b html . _build/html` when you are in the /docs folder.

> [!NOTE]
> Risk Assessment and Adaptation for Critical infrastructurE could always use more documentation, whether as part of the official Risk Assessment and Adaptation for Critical infrastructurE docs, in docstrings, or even on the web in blog posts, articles, and such.