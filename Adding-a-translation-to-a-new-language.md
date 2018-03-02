## Files you need to change

* `libretro-common/include/libretro.h`
* `msg_hash.h`
* `msg_hash.c`
* `Makefile.common`
* `intl/msg_hash_xx.c` (new file)
* `intl/msg_hash_xx.h` (new file)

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
* Search for the `#include "msg_hash_us.h"` line and replace it with `#include "msg_hash_xx.h"`
* Open `Makefile.common`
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

### Example: Addition of Arabic language:
* Commit [45580cb](https://github.com/libretro/RetroArch/commit/45580cb9a8f0fcd0a87f00eadf26d87f05289485)
* Commit [d8f1a08](https://github.com/libretro/RetroArch/commit/d8f1a08a4758851d5530d311303146257cbf8216)

## See also

* [Adding a RetroArch menu option](https://docs.libretro.com/tech/new-menu-options/)
