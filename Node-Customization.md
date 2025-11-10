### Intro
This app is meant to make it easy for you to execute your python code visually, without you having to write the code in a special way (other than type annotating it). However there may be times when you want to improve the experience on the frontend, or add functionalities that are too complex for the frontend to automatically analyze. PNE as a python library add some useful ways to augment your python code for use in the frontend.

Examples for node customization are in this file: [examples/basic_custominfo.py](https://github.com/tristanryerparke/python-node-editor/blob/main/examples/basic_custominfo.py) and can be run with `uv run main.py examples/basic_custominfo.py`

### Docstrings
Docstring analysis is built into PNE by default, when you add a docstring on your function, it appears when you mouse over the function's node in the node picker.

### Node Name
In python function names are restricted to a naming convention, and we might want a prettier name to display on the frontend. To add a custom name you can use the `add_node_options` decorator:

```python
@add_node_options(node_name="Add With Custom Name")
def add_with_custom_name(a: int, b: int) -> int:
    return a + b
```

### Return Value Name
In python arguments have names, but return values don't. To add a name to your function's return value that displays on the frontend, you can use the same decorator:

```python
from app.display import add_node_options
@add_node_options(return_value_name="area")
def calculate_rectangle_area(width: float, height: float) -> float:
    return width * height
```
<img alt="Screenshot 2025-11-10 at 15 27 03" src="https://github.com/user-attachments/assets/506cc3c9-7d69-4e26-9470-30d2b9da154f" />



### Multiple Outputs
Python functions can't really have multiple outputs, you can return a tuple and unpack it, but that tuple is still a single return value.
In node-based editors, you might want a node to have more than one output. PNE provides an easy way to do this, with type annotations as well. For this example please inspect [examples/basic_multiple_outputs.py](https://github.com/tristanryerparke/python-node-editor/blob/main/examples/basic_multiple_outputs.py) and run `uv run main.py examples/basic_multiple_outputs.py`.

```python
from app.schema import MultipleOutputs

class IntegerDivisionOutputs(MultipleOutputs):
    quotient: int
    remainder: int

def integer_division_multiple_outputs(
    numerator: int, denominator: int
) -> IntegerDivisionOutputs:
    quotient = numerator // denominator
    remainder = numerator % denominator
    return IntegerDivisionOutputs(quotient=quotient, remainder=remainder)
```

The `MultipleOutputs` class derives from the pydantic `BaseModel` class and acts a flag to the backend code analysis software to tell it to look for your multiple outputs class and display them. On the frontend, this function will be displayed like this:
<div align="center">
  <img height="300" alt="Screenshot 2025-11-10 at 15 20 08" src="https://github.com/user-attachments/assets/a9e6d239-261f-4d96-a42d-a496da165793" />
</div>

These outputs work identically in the frontend to normal outputs, and can be chained to the inputs of other nodes.