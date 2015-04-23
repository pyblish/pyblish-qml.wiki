Provide users with specifics about why a plug-in failed.

<br>
<br>
<br>

# Introduction

Exception messages are logged when exceptions are raised by plug-ins and are designed for describing the exact resort to take when plug-ins fail.

Contrary to [[Plug-in Documentation]], Exception Messages may get very specific about a problem, such as naming items in a host relevant to the error, or point to a particular portion of the documentation.

<br>
<br>
<br>

# Behaviour

As with [[Log Messages]], the first line of the message is shown by default, subsequent lines are hidden until expanded and follow the same formatting rules as [[Plug-in Documentation]].

<br>
<br>
<br>

# Long messages

If an exception message includes multiple lines, the first line will appear when collapsed and the rest will be revealed once the item is expanded.

```python
raise ValidationError("""This is a long message

And this will appear once expanded.

""")
```

> Hint: consider it good practice to include as much information as is needed here, this is where users are meant to go for specifics about what to do about a particular problem.

<br>
<br>
<br>

# Example

![](https://cloud.githubusercontent.com/assets/2152766/6871170/b72ae512-d498-11e4-9af4-669f3cfa9013.png)
