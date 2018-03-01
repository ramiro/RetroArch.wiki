## How do RetroArch translations work

* The `msg_hash_to_str()` function is used all over the RA code base.
* It accepts one argument, it gets passed an identifier e.g. `msg_hash_to_str(MSG_AUTOSAVE_FAILED)` (taken from [here](../blob/c7c4b723d64b56eeaefa6a29c0d6d7f9854cb3cc/tasks/task_save.c#L310))
* These identifiers are defined by enums in [`msg_hash.h`](../blob/master/msg_hash.h)
* These identifiers are associated to the actual English literals in the [`intl/msg_hash_us.h`](../blob/master/intl/msg_hash_us.h) and [`intl/msg_hash_lbl.h`](../blob/master/intl/msg_hash_lbl.h) files
* For this, a `MSG_HASH()` macro is used. It accepts two arguments: The identifier and the actual English string.
* Example (from [here](../blob/master/intl/msg_hash_us.h#L2016-L2017)):
    ```c
    MSG_HASH(MSG_AUTOSAVE_FAILED,
          "Could not initialize autosave.")
    ```
* Each translation to a language `xx`has a `intl/msg_hash_xx.h` file with a similar structure. Example: German one is [`intl/msg_hash_de.h`](../blob/master/intl/msg_hash_de.h)
* Some language names do take in account the a country variation .e.g. `msg_hash_pt_pt.h` and `msg_hash_pt_br.h`

## Encoding of translation files

* Translations files (`intl/msg_hash_xx.{c,h}`) in general must be UTF-8 encoded
* For some languages, the corresponding translation files need to have a "UTF-8 Unicode (with BOM)" encoding, this is, UTF and a [BOM](https://en.wikipedia.org/wiki/Byte_order_mark). AFAIK this is so because a requirement of the MSVC compiler (Windows platform)

## Semantics of missing translations

When a `intl/msg_hash_xx.h` file doesn't have a `MSH_HASH(ID, "Translation")` entry for a given `DD`, then it could means one of two things:

* Translators haven't (yet) translated the English literal corresponding to `ID`
* The actual translation to the target language is exactly equal to the English one. This is rare but it could happen.  A trivial example: The word "Esperanto" is the same and means the same thing in English and Spanish (and Portuguese, ...)

Currently, there is no way to distinguish between both cases. This is a minor detail but makes impossible for developers and translators to track translation coverage statistics (_"What percentage of the total RA UI literals have been already translated to language X?"_, _"How many literals do I need to translate so the next RA release is fully translated to my language?"_)

The final result at runtime in both cases is that the original English literal is used in the RetroArch UI.

## How to add a new language to RetroArch
* Open `libretro-common/include/libretro.h`
* Add a `RETRO_LANGUAGE_XXXXX` item to the `retro_language` enum just above `RETRO_LANGUAGE_LAST`, using the next available integer value
* Open `msg_hash.h`
* Add a `MENU_ENUM_LABEL_VALUE_LANG_XXXXX` item to the `msg_hash_enums` enum
* Add declaration of a `const char *msg_hash_to_str_xx(enum msg_hash_enums msg)` function
* Add declaration of a `int menu_hash_get_help_xx_enum(enum msg_hash_enums msg, char *s, size_t len)` function
* Open `msg_hash.c`
* Add a
    ```c
    case RETRO_LANGUAGE_XXXXX:
        ret = menu_hash_get_help_xx_enum(msg, s, len);
        break;
    ```
  block inside the `menu_hash_get_help_enum()` function
* Add a
    ```c
    case RETRO_LANGUAGE_XXXXX:
        ret = msg_hash_to_str_xx(msg);
        break;
    ```
  block inside the `msg_hash_to_str()` function
* Add a `MENU_ENUM_LABEL_VALUE_LANG_XXXXX` item to the `msg_hash_enums` enum
* Add declaration of a `const char *msg_hash_to_str_xx(enum msg_hash_enums msg)` function
* Add declaration of a `int menu_hash_get_help_xx_enum(enum msg_hash_enums msg, char *s, size_t len)` function
* Open `makefile.common`
* Add `intl/msg_hash_xx.o` to `OBJS`
* Copy `intl/msg_hash_us.c` to `intl/msg_hash_xx.c`
* Open `intl/msg_hash_xx.c`
* Rename the `menu_hash_get_help_us_enum` function to `menu_hash_get_help_xx_enum`
* Rename the `menu_hash_to_str_us_label_enum` function to `menu_hash_get_help_xx_enum`
* Copy `intl/msg_hash_us.h` to `intl/msg_hash_xx.h`
* Open `intl/msg_hash_us.h`
* Add a
    ```c
    MSG_HASH(MENU_ENUM_LABEL_VALUE_LANG_XXXXX, "Xxxxx")
    ```
  block
* Open `menu/menu_setting.c`
* Add a
    ```c
    modes[RETRO_LANGUAGE_XXXXX] = msg_hash_to_str(MENU_ENUM_LABEL_VALUE_LANG_XXXXX);
    ```
  assignment to the `setting_get_string_representation_uint_user_language()` function
* Example: Addition of Arabic language:
  * Commit [45580cb](https://github.com/libretro/RetroArch/commit/45580cb9a8f0fcd0a87f00eadf26d87f05289485)
  * Commit [d8f1a08](https://github.com/libretro/RetroArch/commit/d8f1a08a4758851d5530d311303146257cbf8216)

## See also

* [Adding a RetroArch menu option](https://docs.libretro.com/tech/new-menu-options/) in the RA developer docs

## TO DO
* Investigate and document `msg_has_xx.c` files