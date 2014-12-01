Pyblish QML can be installed via [`pip`][pip] from the command-line.

```bash
$ pip install pyblish-qml -U
```

The `-U` will ensure all dependencies are up to date. [Having trouble?][faq]

##### Prerequisites

Pyblish QML is built using PyQt5, you'll need to have this available on your system. For Windows, installation may be done via [`pip`][pip] from the command-line.

```bash
$ pip install python-qt5
```

If you use any other platform, I'll assume you know what you're doing.

##### Virtual Environment

For flexibility and advanced usage, Pyblish QML can be installed into a virtual environment.

```bash
$ virtualenv pyblish-qml --no-site-packages
```

Head over to the [virtualenv][] documentation for information on how to activate your virtual environment. You'll need to do this before continuing onto the next step.

```bash
(pyblish-qml) $ pip install pyblish-qml
```

[virtualenv]: http://virtualenv.readthedocs.org/en/latest/virtualenv.html#activate-script

##### Testing

To test things out, you can launch the standalone version of Pyblish QML. The standalone version features a number of instances and plug-ins that help illustrate how the interface works and what you can expect from a live version.

To launch it, navigate to your `/pyblish_qml` directory within your Python installation directory.

```bash
# On Windows
$ python c:\Python27\Lib\site-packages\pyblish_qml\app.py
```

Once launched, a window should pop up looking something like this.

![](https://cloud.githubusercontent.com/assets/2152766/5247657/2a122c80-796c-11e4-94f2-5b9273240d61.gif)

If not, head over to the [FAQ][faq] or [get in contact][chat].

[faq]: https://github.com/pyblish/pyblish-qml/wiki/FAQ
[pip]: https://pypi.python.org/pypi/pyblish-qml
[chat]: https://gitter.im/abstractfactory/pyblish