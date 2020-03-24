# General information

Translations for this project are created via [gettext](https://www.gnu.org/software/gettext/). This means the app creates input POT files (Portable Object Template) for the translator (with the translatable source strings) and uses then the PO files created by the translators with the localized strings.


# POT creation

The creation of the POT is automated via shell scripts.

#### tools/i18n.createPot.sh

Used to create / update the apps POT source file: **translations/oxcoi.pot**. As this script is executed locally an installation of [gettext](https://www.gnu.org/software/gettext/) is required to run this script.  
The created POT file then must be transferred to the translators.

_TODO: create the mentioned script with the following code_

`xgettext -c --no-location --keyword=_translationKey:1,2 --keyword=_translationKey:1 --sort-output -o oxcoi.pot ../lib/src/l10n/l.dart`

## Platform specific steps

### iOS

For iOS additional steps are required as this part of the project contains strings which explain the usage of permissions for the app. Those strings aren't in the POT / PO format, they are located in native InfoPlist.strings files. Two additional scripts will take care of this. _The mentioned scripts are only usable for Open-Xchange employees._

#### /tools/i18n.convertToPot.sh

Creates a POT file from the en.lproj/InfoPlist.strings file and uploads it to our translation service.

#### /tools/i18n.convertFromPo.sh

This script downloads a ZIP file with all relevant translations and extracts it. Afterwards it copies the InfoPlist.strings files into the different .lproj folders.
