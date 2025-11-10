#### Intro to types within the app
The frontend only has support for population or display of certain types (for instance: a number input). However you can add your own types in several different ways: 

#### Model Types
PNE uses [pydantic](https://docs.pydantic.dev/latest/) internally for de/serialization and data validation. If you want to create a _model_ type you can do so as seen in [basic_user_model.py](https://github.com/tristanryerparke/python-node-editor/blob/main/examples/basic_user_model.py)
```python
from pydantic import BaseModel

class Point2D(BaseModel):
    x: float
    y: float

def add_point2d_pydantic(a: Point2D, b: Point2D) -> Point2D:
    return Point2D(x=a.x + b.x, y=a.y + b.y)
```

Then, run `uv run main.py folder_with_files/file_with_funcs.py`, run the frontend and navigate to the types


