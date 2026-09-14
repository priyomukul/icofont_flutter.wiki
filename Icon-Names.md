# Icon Names

Browse the pack at [icofont.com/icons](https://icofont.com/icons). An icon's
name there becomes a constant on `IcoFontIcons` by camel casing it.

| IcoFont name | Constant |
| --- | --- |
| `angry-monster` | `IcoFontIcons.angryMonster` |
| `brand-icofont` | `IcoFontIcons.brandIcofont` |
| `ui-calculator` | `IcoFontIcons.uiCalculator` |
| `law-book` | `IcoFontIcons.lawBook` |
| `rocket` | `IcoFontIcons.rocket` |

The names are not hand-written — they are derived from the glyph names stored
inside `icofont.ttf`, so they track the font exactly. See
**[[Contributing]]** for how that works.

## Finding an icon

Your IDE's autocomplete on `IcoFontIcons.` is the fastest route. Failing that,
every constant is listed in `lib/icofont_flutter.dart` with its original
IcoFont name in a doc comment above it:

```dart
/// The IcoFont `angry-monster` icon.
static const IconData angryMonster =
    IconData(0xe800, fontFamily: _fontFamily, fontPackage: _fontPackage);
```

So a grep over that file finds anything:

```console
grep -i 'rocket' lib/icofont_flutter.dart
```

## Names that are not a straight camel case

Four icons start with a digit, which Dart identifiers cannot, so the number is
spelled out:

| IcoFont name | Constant |
| --- | --- |
| `2checkout` | `IcoFontIcons.twoCheckout` |
| `2checkout-alt` | `IcoFontIcons.twoCheckoutAlt` |
| `500px` | `IcoFontIcons.fiveHundredpx` |
| `5-star-hotel` | `IcoFontIcons.fiveStarHotel` |

Two more code points reuse a glyph that already has a name, so they are named
for what they depict rather than the glyph they share:

| Code point | Constant | Shares a glyph with |
| --- | --- | --- |
| `0xebc7` | `IcoFontIcons.law` | `lawAlt2` (`0xebc0`) |
| `0xef7c` | `IcoFontIcons.logout` | `exit` (`0xef1d`) |

These six names are **public API**. They are pinned in the generator so that a
font update cannot silently rename them out from under your app.

## Stability

Constant names come from the font, so replacing the font could in principle
change one. The generator is built to make that visible rather than silent: it
refuses to emit a name it cannot derive, and CI fails if the committed file
stops matching the font. Renaming an existing constant is treated as a breaking
change.
