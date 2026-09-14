# Upgrading

## To 1.5.0

```yaml
dependencies:
  icofont_flutter: ^1.5.0
```

No code changes are required. Every constant keeps its name and its code point.

### If your build was failing, this is the fix

On 1.4.0 and earlier, the package stopped compiling on current Flutter:

```
Error: The class 'IconData' can't be extended outside of its library because it's a final class.
  class IcoFontData extends IconData {
                            ^
```

Flutter made `IconData` a `final class`, and the package built its icons from a
subclass of it. That is a hard compile error, not a warning, so the package
could not be used at all on Dart 3.

1.5.0 removes the subclass. Icons are plain `IconData` constants that name the
font directly:

```dart
static const IconData rocket =
    IconData(0xee2d, fontFamily: _fontFamily, fontPackage: _fontPackage);
```

That class was private, so nothing you could reference has changed.

### Dart 2 still works

The SDK constraint widened to `>=2.12.0 <4.0.0` — it gained Dart 3 without
dropping the bottom end. If you are still on Dart 2, 1.5.0 is safe to take.

### Also in 1.5.0

- **10 new icons**, purely additive: `figma`, `illustrator`, `photoshop`,
  `discord`, `tiktok`, `sass`, `vuejs`, `vscode`, `visualStudio`, `x`.
- **Every icon is documented**, so IDE hover and the generated API docs show
  which IcoFont icon a constant is.
- **The example app is in the published package**, which 1.4.0 omitted.

Nothing was renamed or removed, so upgrading cannot break an existing usage.

## From 1.2.x or earlier

Go straight to 1.5.0. The releases in between were null-safety migration
(1.3.0, 1.4.0); if you are still pre-null-safety, migrate your app first, since
the package has required null safety since 1.3.0.
