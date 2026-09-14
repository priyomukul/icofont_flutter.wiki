# Contributing

## Layout

```
lib/icofont_flutter.dart   the whole library — generated, do not hand-edit
lib/fonts/icofont.ttf      the font, and the source of truth for names
tool/generate_icons.dart   the generator
example/                   demo app, depends on the package by path
```

## Icons are generated

`lib/icofont_flutter.dart` is derived from the font. Editing it by hand is
pointless: the next regeneration overwrites your change, and CI fails in the
meantime.

```console
dart run tool/generate_icons.dart          # regenerate
dart run tool/generate_icons.dart --check  # fail if the committed file is stale
```

The generator reads two tables out of the TrueType file:

- **`post`** — the glyph names, which become the constant names, camel cased.
- **`cmap`** — the code points, which become the `IconData` values.

It refuses to guess. If a glyph name would not make a legal Dart identifier, or
if two would collide, it stops and tells you which ones, rather than emitting
something broken or silently dropping an icon:

```
Add an entry to nameOverrides for each of these:
0x13ab3 (access-levels) -> "accessLevels" collides with 0x13ab2
```

The fix is to add an entry to `nameOverrides` in the script — never to rewrite
an existing one, since those names are public API. See **[[Icon Names]]**.

## Updating the font

1. Drop the new `icofont.ttf` into `lib/fonts/`.
2. Run `dart run tool/generate_icons.dart`.
3. Read the diff. New constants are fine; a **renamed or removed** constant is
   a breaking change and needs a major version.
4. Add a `CHANGELOG.md` entry naming the new icons.

The generator skips everything above `U+FFFF`, reporting how many it skipped.
That range holds IcoFont's duotone icons, which are stacked glyph pairs that a
single `IconData` cannot represent. The skip is deliberate, not a parser bug.

## Font asset wiring

Three things must agree or every icon renders as a blank box:

- the asset path `lib/fonts/icofont.ttf` in `pubspec.yaml`
- `family: IcoFont` in `pubspec.yaml`
- the `_fontFamily` / `_fontPackage` constants each `IconData` is built with

The last pair is emitted by the generator, so change it in the script's
template, not in the generated file.

## Do not extend IconData

Flutter marked `IconData` a `final class`. A subclass fails to compile outright
— this is exactly what broke 1.4.0. Icons are plain `IconData` constants for
that reason.

## Checks

CI runs on every push and pull request:

```console
dart format --output=none --set-exit-if-changed lib tool example/lib example/test
flutter analyze
dart run tool/generate_icons.dart --check
cd example && flutter test
flutter pub publish --dry-run
```

Run them locally before opening a pull request. Branch off `main` and target
`main`.

## Releasing

Publishing is automated and triggered by a tag, not run by hand:

1. Bump `version:` in `pubspec.yaml`.
2. Add a `CHANGELOG.md` entry.
3. Merge to `main`.
4. Tag and push:

   ```console
   git tag v1.5.0
   git push origin v1.5.0
   ```

The tag must match `pubspec.yaml` or pub.dev rejects the upload. The workflow
authenticates with OIDC, so there is no token stored in repository secrets.
