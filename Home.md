# icofont_flutter

The [IcoFont](https://icofont.com) icon pack as a Flutter icon pack — **2,105
icons** exposed as `IconData` constants, usable anywhere Flutter takes an icon.

The font ships inside the package, so there is nothing to declare in your own
`pubspec.yaml` beyond the dependency itself, and no dependency beyond Flutter.

## Install

```console
flutter pub add icofont_flutter
```

Or by hand, in the `dependencies:` section of your `pubspec.yaml`:

```yaml
dependencies:
  icofont_flutter: ^1.5.0
```

Then `flutter pub get`.

## Quick start

```dart
import 'package:flutter/material.dart';
import 'package:icofont_flutter/icofont_flutter.dart';

class MyWidget extends StatelessWidget {
  const MyWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return IconButton(
      icon: const Icon(IcoFontIcons.brandIcofont),
      onPressed: () => debugPrint('Hey, there'),
    );
  }
}
```

Every icon is a `static const IconData` on `IcoFontIcons`, so it works with
`Icon`, `IconButton`, `BottomNavigationBarItem`, `Tab`, `ListTile.leading` —
anything that takes an `IconData`.

## Requirements

| | |
| --- | --- |
| Dart | `>=2.12.0 <4.0.0` |
| Flutter | `>=1.17.0` |
| Platforms | Android, iOS, Web, macOS, Windows, Linux |
| License | MIT |

Works on both Dart 2 and Dart 3. If you are coming from 1.4.0 or earlier and
hit a build failure, see **[[Upgrading]]**.

## Pages

- **[[Usage]]** — sizing, colour, theming, and the widgets icons plug into
- **[[Icon Names]]** — how an IcoFont name maps to a constant, and how to find one
- **[[Upgrading]]** — what changed in 1.5.0, and the Dart 3 build failure it fixes
- **[[Contributing]]** — regenerating icons, updating the font, releasing

## Credits

Icons by the [IcoFont](https://icofont.com) team, who made this pack free for
everyone. This package only wraps their work for Flutter.
