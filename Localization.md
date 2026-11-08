Thank you for showing interest in localizing eqTrainer!

This page explains what you need to know to translate the project.

## Localization

eqTrainer keeps all of its text in one `.arb` file per language, located in [`lib/l10n/`](https://github.com/potatosalad775/eqTrainer/tree/master/lib/l10n). Each file is named after its language code, such as `app_ko.arb` for Korean.

[`app_en.arb`](https://github.com/potatosalad775/eqTrainer/blob/master/lib/l10n/app_en.arb) is the English original, and every other language is translated from it.

### Adding a new language

1. Copy `app_en.arb` and rename it with your language code, such as `app_fr.arb` for French.
2. Change `@@locale` at the top of the file to your language code.
3. Translate every value, including `languageName`. This is your language's name written in that language (such as `Français`, not `French`), and it appears in the language picker.
4. Delete the entries starting with a single `@`, such as `@languageName`. They hold notes and technical details, and only the English file needs them. Read any `description` first, as it may help you translate that text.

When you're done, send your `.arb` file to transaction@kakao.com or Github issue and I will add it to the project.

### Improving an existing language

Edit that language's `.arb` file and send it to the same address, or open a Pull Request.

### Making a Pull Request

Of course, if you're familiar with Flutter, you can always make a Pull Request. :)

Changes to an existing language only touch its `.arb` file. A new language also needs its code added to `CFBundleLocalizations` in `ios/Runner/Info.plist`.

Then run the localization tests, which catch missing translations and placeholders:

```
fvm flutter test test/l10n_test.dart
```

## Things you should know

### Syntax of .arb

An `.arb` file is a JSON file. It contains text as pairs of a 'key' and a 'value'.

Each one is wrapped in double quotation marks (`"`), and the two are joined by a colon (`:`). Pairs are separated by commas (`,`), but the last pair in the file must not have a comma after it.

* The 'key' comes before the colon and is written in camelCase. Don't translate these.
* The 'value' comes after the colon. These are the ones you should translate.

```
// English
"sessionButtonSubmit": "Submit",
// Korean
"sessionButtonSubmit": "제출하기",
```

The `// English` and `// Korean` lines here are only labels for this example. Don't add comments to the `.arb` file, because JSON doesn't allow them.

Keep any `\n` in a value. It starts a new line in the app.

### Text with parameters

Some text contains parameters, which the app replaces with real values. A parameter is a name in curly braces, such as `{index}`.

You can move a parameter to wherever it fits your sentence, but don't translate or rename it.

```
// English
"sessionSnackbarIncorrect": "Incorrect! the correct answer was {index}.",
// Korean
"sessionSnackbarIncorrect": "오답입니다! 올바른 정답은 {index}이었습니다.",
// DO NOT TRANSLATE PARAMETERS! = {index}
```

### Plurals

Some text changes depending on a number, and each form is written as a complete sentence:

```
"audioSettingRecompressDone": "{count, plural, one{Recompressed {count} clip, freeing {saved}} other{Recompressed {count} clips, freeing {saved}}}",
```

Translate only the sentences inside each form. Keep `{count, plural,` and the form names (`one`, `few`, `many`, `other`) exactly as they are.

Languages use different forms, so use the ones your language needs. The [CLDR plural rules](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html) list them for each language.

| Language | Forms |
|---|---|
| English | `one`, `other` |
| Russian, Ukrainian | `one`, `few`, `many`, `other` |
| Korean | None. Write a single sentence and use `{count}` directly |

Unless your language has no plural forms, always include `other`, which is used when no other form matches.

Write `{count}` in each sentence instead of a fixed number like "1". In Russian and Ukrainian, for example, `one` also applies to 21 and 31.

```
// Korean has no plural forms
"audioSettingRecompressDone": "클립 {count}개를 다시 압축하여 {saved}를 확보했습니다",
```
