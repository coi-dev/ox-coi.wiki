We use the following sources as coding guidelines.

* For Swift we use TODO
* For Java code we use the Google Java guidelines https://google.github.io/styleguide/javaguide.html
* For Dart code we use the official dart guidelines https://www.dartlang.org/guides/language/effective-dart/documentation

Additionally we apply the following rules.

# Flutter / Dart

## Internal structure

* Everything is a widget, so no methods which return widgets should be created. Create wrapper widgets instead
* Every parameter given to a widget or within a event / state context must be named  

## Naming

### Widgets / States

* Stateless and stateful widgets should get no prefix or suffix (e.g. ChatList)
* State objects should get the suffix **State** (e.g. ChatListState)

### Create and destroy logic / state methods

* As Flutter uses the words build and create pretty extensively for UI handling, we should avoid those when creating methods which manage logic or states
  * Create / setup methods should start with **setup**
  * Tear down / destroy methods should start with **tearDown**

### Create and destroy UI methods

* As Flutter uses the words build and dispose for UI tasks, we should also do so when providing widgets
  * Create / setup methods should start with **build**
  * Tear down / destroy methods should start with **dispose**

### General advice ###

* If components belong together the name should state that by prefixing the context
* A name should be structured starting with the context, continuing with actual name and if necessary suffixed with a programming language specific word (e.g. ContactManagerMixin, context = Contact, name = Manager, programming language specific word = Mixin) 

## Widgets ##

* Every widget should call super with at least the key parameter 

## Internationalization

* Don't use strings directly within source files (e.g. _ButtonText("Login")_) 
* The l10n package should get used 
  * Define the strings in localizations.dart
  * Use the strings via _AppLocalizations.of(context).IDENTIFIER_OF_THE_STRING_;

## Dimensions

* Don't use dimension values directly within source files (e.g. _Padding(8.0)_)
* The dimensions.dart located in the ui package should get used
  * Every entry in this file should be a constant
  * Duplicated values are fine if the context of the constant differs
  * Entries are used by importing dimensions.dart and using the constants directly (e.g. _listItemPadding_)

## Colors

* Don't use color values directly within source files (e.g. _Colors.red_)
* The color.dart located in the ui package should get used
  * Every entry in this file should be a constant
  * Duplicated values are fine if the context of the constant differs
  * Entries are used by importing colors.dart and using the constants directly (e.g. _onBackground_)

## TextStyles

* Don't use text styles directly within source files if multiple values are applied (e.g. _TextStyle(color: Colors.red, ..., ...)_), for single values (e.g. only _color:_) direct usage is allowed
* If possible every text style should extend existing Flutter styles. Use _Theme.of(context).textTheme_
* The styles.dart located in the ui package should get used to extend existing Flutter styles
  * Every entry in this file should be a constant
  * Duplicated values are fine if the context of the constant differs
  * Entries are used by importing styles.dart and using the constants directly (e.g. _primaryW500_)

## Utils

Beside the mentioned classes other utils exists. If generic functionality is needed please check first if a utility class already provides the required functions. If this is not the case a new utility class should be created or an existing one should get extended to avoid duplicated code.

## File structure

 * Stateless, stateful and state classes of one context should be located in one file
   * Classes should be library private (prefixed with an underscore) if possible
 * Events and states for BloC classes should be located in one file
 * All files referring to a context (e.g. contacts) should be located in one package

## Testing

### Keys

To be able to test the app via integration or widget tests we needs keys for all important widgets, so the tests are able to identify the widgets. 

* Every widget which allows user interaction (buttons, text fields and so on) should have a key
* Keys are defined as constants in _utils/keyMapping.dart_
  * Use in production code _Key(keyProviderSignInEmailTextField)_
  * Use in test code _find.byValueKey(keyProviderSignInEmailTextField)_
* Naming (e.g. keyProviderSignInEmailTextField)
  * Starts with "key" as prefix
  * Followed by the global context, so the file or class, e.g. "ProviderSignIn"
  * Followed by the context within the file or class, e.g. "Email"
  * Followed by the type of the widget, e.g. TextField (shortening is allowed, as long as the context is still understandable, e.g. TextField is allowed if a ValidatableTextFormField is used)