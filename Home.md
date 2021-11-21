<h1 align="center">How To Install</h1>

1. Download the [library](https://github.com/themixray/ew32g/archive/refs/heads/main.zip)
2. Put library near the `main.py`
3. Complete!

<p align="center">
  <b>
    The folder tree should look like this
  </b>
</p>

```
project
├───main.py
└───ew32g
    ├───console.py
    ├───window.py
    └───__init__.py
```
<h1 align="center">Getting Started</h1>
<p align="center">
  Resize and center calculator.
</p>

```python
import ew32g

win = ew32g.window('Calculator')
win.resize(456,654)
win.center()
```

<p align="center">
  Maximize and screenshot console.
</p>

```python
import ew32g

ew32g.console.maximize()
ew32g.console.screenshot('console.png')
```

