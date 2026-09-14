# Usage

## The basics

```dart
import 'package:flutter/material.dart';
import 'package:icofont_flutter/icofont_flutter.dart';

const Icon(IcoFontIcons.rocket)
```

Icons are `const`, so prefer `const Icon(...)` — it lets Flutter skip rebuilding
them.

## Size and colour

These come from `Icon`, exactly as they do for Material icons:

```dart
const Icon(
  IcoFontIcons.rocket,
  size: 48,
  color: Colors.indigo,
)
```

With no `size` or `color`, an icon inherits from the nearest `IconTheme`:

```dart
IconTheme(
  data: const IconThemeData(color: Colors.teal, size: 32),
  child: const Row(
    children: <Widget>[
      Icon(IcoFontIcons.home),
      Icon(IcoFontIcons.search),
      Icon(IcoFontIcons.gear),
    ],
  ),
)
```

## Where icons fit

Anything that accepts an `IconData`:

```dart
// Buttons
IconButton(
  icon: const Icon(IcoFontIcons.heart),
  onPressed: () {},
)

// Navigation
BottomNavigationBarItem(
  icon: const Icon(IcoFontIcons.home),
  label: 'Home',
)

// Tabs
const Tab(icon: Icon(IcoFontIcons.chat), text: 'Messages')

// List rows
ListTile(
  leading: const Icon(IcoFontIcons.folder),
  title: const Text('Documents'),
)

// Buttons with a label
ElevatedButton.icon(
  icon: const Icon(IcoFontIcons.download),
  label: const Text('Download'),
  onPressed: () {},
)
```

## Inside text

Because an icon is just a glyph in a font, it can sit inline in a `RichText`
via `WidgetSpan`:

```dart
const Text.rich(
  TextSpan(
    children: <InlineSpan>[
      TextSpan(text: 'Starred '),
      WidgetSpan(child: Icon(IcoFontIcons.star, size: 16)),
    ],
  ),
)
```

## Theming every icon at once

`IconTheme` applies to the whole subtree, so a single `Theme` entry styles both
Material and IcoFont icons:

```dart
MaterialApp(
  theme: ThemeData(
    iconTheme: const IconThemeData(color: Colors.deepPurple, size: 28),
  ),
  home: const MyPage(),
)
```

## What is not available

The font also carries IcoFont's **324 duotone icons**, and this package does not
expose them. A duotone icon is drawn as two stacked glyphs — one per colour
layer — which a single `IconData` constant cannot express. Only the 2,105
single-layer icons are available.
