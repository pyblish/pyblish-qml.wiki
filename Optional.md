Plug-ins can be made optional by adding a particular attribute to your plug-ins.

```python
class MyPlugin(...):
   optional = True
```

When a plug-in is optional, it will allow artists to choose whether or not it should perform any processing.