#### Intro to types within the app
PNE detects the all the input and output types specified on the functions it analyzes for use in the frontend. However without writing your own TS components, the frontend only has support for input/output display of certain types (for instance: a number input). You can add your own types in several different ways as shown on this page.

#### Builtin Types
Right now PNE is mostly only capable of doing stuff with `int`,`float`,`str` and unions of those types. However please see how you can create aliases and user models below.

#### Union Types
A function annotated with a union input type can be displayed by the frontend as long as both types have display support. The code below:
```python
def add_with_union(a: int | float, b: int) -> float:
    return a + b
```
And the running of the backend on it: `uv run pne-run-backend -v examples/basic_union_args.py` will result in a small menu being added to the respective input in the frontend, which allows you to choose which input component you want to use based on the types allowed by the union. The default input component is the first type defined in the union. Note that the older `Union[int, float]` definition will also work. 
<img alt="Screenshot 2025-11-20 at 16 40 21" src="https://github.com/user-attachments/assets/0192f7d1-f788-4288-bd2f-9a0e24823343" />




#### User Model Types
PNE uses [pydantic](https://docs.pydantic.dev/latest/) internally for de/serialization and data validation. If you want to create a _model_ type you can do so as seen in [basic_user_model.py](https://github.com/tristanryerparke/python-node-editor/blob/main/examples/basic_user_model.py)
```python
from app.schema import UserModel

class Point2D(UserModel):
    x: float
    y: float

def two_point_distance(a: Point2D, b: Point2D) -> float:
    """Calculates the distance between two 2D points."""
    return ((a.x - b.x) ** 2 + (a.y - b.y) ** 2) ** 0.5
```

Then, run `uv run pne-run-backend -v examples/basic_user_model.py`, run the frontend and navigate to the types display on the left side. You will see that PNE detected your user model since it was used in type annotation of the function defined in the file. The green dot shows that the frontend has the correct components to display it. 
<img alt="Screenshot 2025-11-20 at 15 44 27" src="https://github.com/user-attachments/assets/825c1661-67af-4f9b-9ac9-7381c295ef32" />

Also note that in the nodes panel, there are an extra two nodes with an `auto` flag. These nodes were created automatically upon the detection of the `Point2D` user model, and can be used to construct the model from it's field values, or deconstruct the model into it's field values in order to access them as a normal value. Usage is as shown below:
<img alt="Screenshot 2025-11-20 at 16 02 22" src="https://github.com/user-attachments/assets/1784430f-f22b-4e41-ba2a-485fd66ea73a" />

