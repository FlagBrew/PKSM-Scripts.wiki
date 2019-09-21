## Value Access
```c
int sav_get_value(enum SAV_Field field, ...);

enum SAV_Field
{
    SAV_OT_NAME,
    SAV_TID,
    SAV_SID,
    SAV_GENDER,
    SAV_COUNTRY,
    SAV_SUBREGION,
    SAV_REGION,
    SAV_LANGUAGE,
    SAV_MONEY,
    SAV_BP,
    SAV_HOURS,
    SAV_MINUTES,
    SAV_SECONDS,
    SAV_ITEM
};

// example usage
char *otName = (char *)sav_get_value(SAV_OT_NAME);
int tid = sav_get_value(SAV_OT_TID);
int firstMedicine = sav_get_value(SAV_ITEM, Medicine, 0);
```
Used to get values out of the currently loaded save. Most fields will not require even a second argument. See below for what fields are available. Notable caveats and arguments are:
- `SAV_OT_NAME`: Returns a UTF-8 formatted string that must be manually freed. Cast to `char*` to use it properly
- `SAV_TID` and `SAV_SID`: Both return the 5-digit format
- `SAV_ITEM`: Requires an `enum Pouch` (see [General Enums and Structs: Pouch](PicoC-Basics#pouch)) and a slot number. Returns the item ID of the specified slot


## Strings
```c
char* sav_get_string(unsigned int offset, unsigned int codepoints);
```
Used to get a UTF-8 encoded string from an arbitrary offset in the save, stopping at the null terminator.
- `codepoints` is the character limit, including the null terminator.
- Returned string must be manually freed.

> **NOTE**: This was added to the API *after* the release of PKSM 7.0.1


```c
void sav_set_string(char* string, unsigned int offset, unsigned int codepoints);
```
Used to write a UTF-8 string to an arbitrary offset in the save, and overwrites unnecessary bytes with 0. `codepoints` is the character limit, including the null terminator.


## Box Data Encryption
```c
void sav_box_decrypt();
void sav_box_encrypt();
```
**IMPORTANT**: These should *always* be used as a pair and *always* in this order. Mixing them or not using them in pairs *will* produce unpredictable results.

Any edits you aim to make should be done after calling `sav_box_decrypt` and before calling `sav_box_encrypt`.
