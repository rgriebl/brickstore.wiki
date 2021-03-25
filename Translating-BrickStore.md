Currently maintained translations:
- English
- German
- French

Partial, currently unmaintained translations:
- Dutch
- Slovene

See also this file for a list of (ex) maintainers: <https://github.com/rgriebl/brickstore/blob/master/translations/translations.xml>

If you want to translate BrickStore into another language, you need to do three things:

### Get the translation source file

Check if a (partial) translation already exists for the language you are aiming for here: <https://github.com/rgriebl/brickstore/blob/master/translations>
If it doesn't exist yet, then please open an issue on GitHub, so that I can add that language to the build process first.

If it does already exist, you need to download the `brickstore_XX.ts` file. You can either use `git` commands to clone the repository, or you can simply just download the one file using GitHub's web interface: in the list of translations files (see link above), click the language of your choice, then right-click the `Raw` button and select `Save Link as...` from your browser's context menu.

### Run the translation tool, called Qt Linguist

If you are using Windows, you can download a standalone version of Linguist from here: <https://github.com/thurask/Qt-Linguist/releases>

Linux users can just install it: for Debian/Ubuntu the package is called `qttools5-dev-tools`

Qt Linguist is quite powerful tool, but also comes with a [complete manual](https://doc.qt.io/qt-5/qtlinguist-index.html).
Please make sure to read through the `Translators` section.

BrickStore makes heavy use of plural form disambiguation, so often times a single translation is not enough. In addition to the Qt Linguist manual, there's more background information to be found in the Qt 5 documentation [here](https://doc.qt.io/qt-5/i18n-source-translation.html#handling-plurals) and [there](https://doc.qt.io/qt-5/i18n-plural-rules.html).

### Testing your changes locally

From the Qt Linguist tool, generate a binary representation (`brickstore_XX.qm`) of your translation work via `File` > `Release As...`.
Now (re)start BrickStore with the additional command line option `--load-translation path/to/brickstore_XX.qm`

BrickStore will start with your specified `qm` file. If you switch languages in the Settings dialog, your custom translation will not be used anymore until you restart BrickStore again with the aforementioned command line option.

### Get your translations into BrickStore

If know your way around GitHub, then the easiest thing would be open a pull-request with your changes. If you just downloaded the TS file in the first place, then please open a new issue and attach your modified TS file. I will then merge it into the next release.
