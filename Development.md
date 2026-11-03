# Development

```bash
flutter run -d linux
flutter analyze
flutter test
flutter test --update-goldens test/golden_test.dart
flutter test test/bench/library_bench.dart
```

`tool/gen_test_library.py` generates a test library of synthetic tones, with tags, covers and lyrics. It needs `ffmpeg`.

## Code

- Widgets in `lib/src/ui/` follow atomic design: `atoms`, `molecules`, `organisms`, `templates` and `pages`.
- Texts live in the `.arb` files in `lib/l10n/`, in English and Portuguese.
- Colors come from the theme, and everything clickable has a name for screen readers and a keyboard path.
- The audio engine is libmpv, behind `PlayerEngine`. The library is SQLite, in an isolate.

## Releases

Each push to `master` runs the CI, and semantic-release takes the version from the commits: `feat` bumps the minor, `fix` the patch and `BREAKING CHANGE` the major.

The version commit (`pubspec.yaml` and `lib/src/version.dart`) goes back to `master` with `[skip ci]`, so run `git pull --rebase` before each push.

## Psito OS

The player does not depend on [Psito OS](https://github.com/francisceioseph/psito-os). The `examples/player_psito` project there imports it by tag and adds what links it to the system.
