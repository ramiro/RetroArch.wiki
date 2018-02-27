# How do RetroArch translations work

* The `msg_hash_str()` macro is used all over the RA code base.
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

## See also

* [Adding a RetroArch menu option](https://docs.libretro.com/tech/new-menu-options/) in the RA developer docs

## TO DO
* Semantics of 
  * Untranslated literals
  * Literals (usually one word) which have the same written form both in English original and in the translation
* Some files have BOM
* Mention `msg_has_xx.c` files