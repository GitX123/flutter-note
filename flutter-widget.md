# Flutter Widget
Widgets are the buidling blocks of flutter app UI which could be the physical compoments, such as texts and buttons, and layout effects, such as padding and alignment.

## Building Widgets
For each widget, there is a `build()` method which returns a widget object to be rendered on the screen. This method is also called when it is needed to re-render a widget, such as a state change.

```dart
@override
Widget build(BuildContext context) {
	...
}
```

## Widget State
There are two main classes of widgets:
* Stateless Widgets
* Stateful Widgets

Stateful widgets are rebuilt based on their respect widget states (e.g. a button triggered to change states). Stateful widgets and their states are separated in different class declarations.
```dart
class CounterWidget extends StatefulWidget {
  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }
  
  @override
  Widget build(BuildContext context) {
    return Text('$_counter');
  }
}
```

### State Related Methods

## Common Widgets
It is recommended to get familiar with the following commonly used widgets:
* Layout
    * Container
    * Scaffold, AppBar
    * Row, Column
* Physical
    * Text, TextField
    * Button, ElevatedButton

# Resources
* https://docs.flutter.dev/get-started/fundamentals/widgets
* https://docs.flutter.dev/ui/widgets