Pyblish QML provides a custom QML module called `Pyblish`.

```qml
import Pyblish 0.1
```

This module contains generic graphical elements used throughout the UI, such as buttons and labels.

**Available components**

- [Action][]
- [ActionBar][]
- [AwesomeIcon][]
- [AwesomeButton][]
- [Button][]
- [CheckBox][]
- [Ink][]
- [Icon][]
- [IconButton][]
- [Label][]
- [Object][]
- [ProgressBar][]
- [SpinBox][]
- [View][]
- [TabBar][]
- [TabView][]
- [TextArea][]
- [TextField][]
- [Tooltip][]
- [Theme][]
- [Utils][]


See the [/tests][tests] directory for examples on usage.


[tests]: ../blob/master/pyblish_qml/qml/Pyblish/tests
[Action]: ../blob/master/pyblish_qml/qml/Pyblish/Action.qml
[ActionBar]: ../blob/master/pyblish_qml/qml/Pyblish/ActionBar.qml
[AwesomeIcon]: ../blob/master/pyblish_qml/qml/Pyblish/AwesomeIcon.qml
[AwesomeButton]: ../blob/master/pyblish_qml/qml/Pyblish/AwesomeButton.qml
[Button]: ../blob/master/pyblish_qml/qml/Pyblish/Button.qml
[CheckBox]: ../blob/master/pyblish_qml/qml/Pyblish/CheckBox.qml
[Ink]: ../blob/master/pyblish_qml/qml/Pyblish/Ink.qml
[Icon]: ../blob/master/pyblish_qml/qml/Pyblish/Icon.qml
[IconButton]: ../blob/master/pyblish_qml/qml/Pyblish/IconButton.qml
[Label]: ../blob/master/pyblish_qml/qml/Pyblish/Label.qml
[Object]: ../blob/master/pyblish_qml/qml/Pyblish/Object.qml
[ProgressBar]: ../blob/master/pyblish_qml/qml/Pyblish/ProgressBar.qml
[SpinBox]: ../blob/master/pyblish_qml/qml/Pyblish/SpinBox.qml
[View]: ../blob/master/pyblish_qml/qml/Pyblish/View.qml
[TabBar]: ../blob/master/pyblish_qml/qml/Pyblish/TabBar.qml
[TabView]: ../blob/master/pyblish_qml/qml/Pyblish/TabView.qml
[TextArea]: ../blob/master/pyblish_qml/qml/Pyblish/TextArea.qml
[TextField]: ../blob/master/pyblish_qml/qml/Pyblish/TextField.qml
[Tooltip]: ../blob/master/pyblish_qml/qml/Pyblish/Tooltip.qml
[Theme]: ../blob/master/pyblish_qml/qml/Pyblish/Theme.qml
[Utils]: ../blob/master/pyblish_qml/qml/Pyblish/Utils.qml

<br>
<br>
<br>

# Example

**Ink.qml**

```qml
import QtQuick 2.3
import Pyblish 0.1


Rectangle {
    color: "brown"

    Ink {
        anchors.fill: parent
    }
}
```