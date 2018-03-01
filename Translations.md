# Translations

## How do RetroArch translations work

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
* 
## Semantics of missing tranlations

When a `intl/msg_hash_xx.h` file doesn't have a `MSH_HASH(ID, "Translation")` entry fora given ÌD`, then it could means one of two things:

* The translator hasn't (yet) translated the English literal corresponding to `ID`
* The actual trsnalation to the target language is exactly equal to the english one. This is rare but it could happen. A trivial example: The word "Esperanto" is the same and means the same thing both in English and in Spanish (an Portuguese, ...)

Currently, there is no way to distinguish between both cases. This is a minor detail but makes impossible for translators to actually know translation coverage statistics ("What percentage of the total RA UI literals have been already translated to my language?", "How many literals do I need to translate so the next RA release is fully translated to my language?")

The final result at runtime in both cases is that the original English liuteral is used in the RetroArch UI.

## See also

* [Adding a RetroArch menu option](https://docs.libretro.com/tech/new-menu-options/) in the RA developer docs

## TO DO
* Some files have BOM
* Mention `msg_has_xx.c` files