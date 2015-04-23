Provide users with information about what happens during the processing of a plug-in.

<br>
<br>
<br>

# Introduction

Logging is visualised by it's 5 levels of severity.

1. Debug
2. Info
3. Warning
4. Error
5. Critical

Each produced via it's corresponding call to `self.log` within a plug-in.

```python
class MyValidator(...):
    ...
    def process_instance(...):
        self.log.debug("e=mc^2")
        self.log.info("Processing instance..")
        self.log.warning("Something may be wrong..")
        self.log.error("Something's *definitely* wrong!")
        self.log.critical("Call the president!")
```

Each level is then represented by its unique color, starting from Blue moving into Red.

<br>
<br>
<br>

# Details

A log message may be short or span multiple lines. Only the first line is visualised unless an item is expanded. Once expanded, similar rules apply to parsing as the parsing of docstring ([[See Plug-in Documentation|plug-in-documentation]]) for more information.

**Short version**

![image](https://cloud.githubusercontent.com/assets/2152766/6871306/93128bac-d499-11e4-9580-3e14b634e061.png)

**Expanded version**

![image](https://cloud.githubusercontent.com/assets/2152766/6871329/b0722da6-d499-11e4-9e0c-d97af68204db.png)

<br>
<br>
<br>

# Example

![image](https://cloud.githubusercontent.com/assets/2152766/6871170/b72ae512-d498-11e4-9af4-669f3cfa9013.png)
