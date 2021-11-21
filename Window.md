<h1 align="center">Initialization</h1>
<p align="center">Finding window by title.</p>

```python
ew32g.window(title)
```
Returns **window**

<h1 align="center">Get window hwnd</h1>
<p align="center">HWND is a "handle to a window" and is part of the Win32 API.</p>

```python
window.hwnd
```
Returns **int**

<h1 align="center">Focus window</h1>
<p align="center">Bring window to top, set foreground window.</p>

```python
window.focus()
```
Returns **None**

<h1 align="center">Show window</h1>
<p align="center">Show window after hiding window.</p>

```python
window.show()
```
Returns **None**

<h1 align="center">Hide window</h1>
<p align="center">Hide window bebfore showing window.</p>

```python
window.hide()
```
Returns **None**

<h1 align="center">Move window</h1>
<p align="center">Move window to absolute coordinates.</p>

```python
window.move(x, y)
```
Returns **None**

<h1 align="center">Resize window</h1>
<p align="center">Change size of window.</p>

```python
window.resize(width, height)
```
Returns **None**

<h1 align="center">Minimize window</h1>
<p align="center">Make the minimum available window size.</p>

```python
window.minimize()
```
Returns **tuple**

<h1 align="center">Maximize window</h1>
<p align="center">Make the maximum available window size.</p>

```python
window.maximize()
```
Returns **tuple**

<h1 align="center">Get window title</h1>
<p align="center"></p>

```python
window.title
```
Returns **str**

<h1 align="center">Is window visible</h1>
<p align="center">To change this value, there are a hide() and show().</p>

```python
window.visible
```
Returns **bool**

<h1 align="center">Get window position</h1>
<p align="center">To change this value, there is a move function.</p>

```python
window.position
```
Returns **tuple**

<h1 align="center">Get window size</h1>
<p align="center">To change this value, there is a resize function.</p>

```python
window.size
```
Returns **tuple**

<h1 align="center">Screenshot window</h1>
<p align="center"></p>

```python
window.screenshot(path)
```
Returns **str**

<h1 align="center">Сenter the window</h1>
<p align="center">Position the window in the center of the screen/specified coordinates.</p>

```python
window.center(x=SCREEN_WIDTH,y=SCREEN_HEIGHT)
```
Returns **None**

<h1 align="center">Destroy the window</h1>
<p align="center">To be honest, I haven't tested this function, but it should work.</p>

```python
window.destroy()
```
Returns **None**
