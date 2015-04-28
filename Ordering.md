Control the order of execution for your plug-ins.

<br>
<br>
<br>

### Introduction

Plug-ins are ordered via an inherited `order` attribute. Each type of plug-in default to a particular order which looks like this.

```yaml
Selector: 0
Validator: 1
Extractor: 2
Conform: 3
```

You can find their attribute in the [API documentation](http://docs.pyblish.com/en/latest/#pyblish.plugin.Selector) too.

<br>
<br>
<br>

### Usage

By incrementing the order, you can offset how they are sorted and executed.

```python
class ValidateAfter(pyblish.api.Validator):
   ...
   order = pyblish.api.Validator.order + 0.5
```

Which would cause the validator to process after all other validators.

You could then extend upon this with something like.

```python
class ValidateFirst(pyblish.api.Validator):
   ...
   order = pyblish.api.Validator.order + 0

class ValidateSecond(pyblish.api.Validator):
   ...
   order = pyblish.api.Validator.order + 0.1

class ValidateThird(pyblish.api.Validator):
   ...
   order = pyblish.api.Validator.order + 0.2
```

However, keep in mind that the order attribute is global and includes all plug-ins; including selectors and extractors. So if you were to do:

```python
class ValidateSecond(pyblish.api.Validator):
   ...
   order = 6
```

You'll be certain to cause problems. (When is this one run?)

To have a look at the default orders, you can print them, or look to the http://docs.pyblish.com.

```python
>>> import pyblish.api
>>> pyblish.api.Selector.order
0
>>> pyblish.api.Validator.order
1
>>> pyblish.api.Extractor.order
2
```

In production, I would suggest you subclass the plug-in classes to make things explicit.

**pipeline.py**

```python
import pyblish.api

class DefaultValidator(pyblish.api.Validator):
     order = pyblish.api.Validator.order + 0.5

class PreValidator(pyblish.api.Validator):
     order = pyblish.api.Validator.order + 0.0

class PostValidator(pyblish.api.Validator):
     order = pyblish.api.Validator.order + 0.9
```

And then use these for your plug-ins instead.


**/my_plugins/validate_something.py**

```python
import pipeline

class ValidateSomething(pipeline.PostValidator):
    ...
```

As you modify order, Pyblish QML will display the resulting order of each plug-in in the list of plug-ins.