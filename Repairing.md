Provide users with programmatic repair of failed validation.

> Repair is implemented on a provisional basis. Discuss [here](https://github.com/pyblish/pyblish-qml/issues/37).

<br>
<br>
<br>

### Introduction

Repairing is used as a means of combating failing validations, in cases where a solution is programmable.

Repairing allows you to make modifications to an instance in case where a plug-in fails. For example, one of your validators check for an appropriate naming convention but fails. You can then have your validator attempt a *repair* of what went wrong.

Repair implementation are prefixed with `repair_` and are found in the same location as your `process_context` and `process_instance`.

**Example**

```python
class ValidateName(...):
    def repair_context(self, context):
       ...

    def repair_instance(self, instance):
       ...
```

When any of these are implemented, they will appear in the GUI upon a plug-in failing. Triggering them will activate your implementation.

Similar to processing, repair can either return quietly, indicating success, or raise an exception with which a message may be passed to the GUI.

<br>

![](https://cloud.githubusercontent.com/assets/2152766/7021167/f893ebd0-dd16-11e4-9ae2-bc23b4767f98.gif)
