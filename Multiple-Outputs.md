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

The `MultipleOutputs` class derives from the pydantic `BaseModel` class and acts a flag to the backend code analysis software to tell it to look for your multiple outputs class and display them. You can name the class anything you like, as long as it subclasses `MultipleOutputs`. On the frontend, this function will be displayed like this:
<div align="center">
  <img height="300" alt="Screenshot 2025-11-10 at 15 20 08" src="https://github.com/user-attachments/assets/a9e6d239-261f-4d96-a42d-a496da165793" />
</div>

These outputs work identically in the frontend to normal outputs, and can be chained to the inputs of other nodes.