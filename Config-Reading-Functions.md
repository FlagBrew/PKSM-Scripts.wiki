All these functions return the values exactly as they appear in PKSM's `config.json`

```c
char* cfg_default_ot();
```

- Returns the OT name as a UTF-8 encoded string
- Due to the different generations storing strings in different formats, a few utility functions have been provided for working with strings
    - `pkx_set_value` can be used for writing to a Pokémon's data. See [PKX Editing Functions](PKX-Editing-Functions) for more info.
    - `sav_set_string` is for writing to an arbitrary location in the save. See [Save Access Functions](Save-Access-Functions) for more info.
    - `utf8_to_utf16` and `utf16_to_utf8` (see [Text Functions](Text-Functions)) are for converting between the UTF-8 format (the format expected by scripting API functions) and the UTF-16 format (the format used to store strings in most supported Pokémon games)
- Older generations have smaller OT name limits so depending on the contents of the default OT field and the generation(s) you're editing your script may have to trim the string to fit
- The returned string must be manually freed


```c
unsigned short cfg_default_tid();
unsigned short cfg_default_sid();
```
Return 5-digit IDs in the range of 0 to 65,535


```c
int cfg_default_day();
int cfg_default_month();
int cfg_default_year();
```
Return the respective pieces of the configured default date
- Scripts should check the result of `cfg_default_year()` to make sure it is the correct format for the intended usage (i.e. 2-digit or 4-digit) and modify it if necessary
- On PKSM versions 7.0.1 and below, these will return `0` if the user has their default date configured to `0`. This may cause odd results if how you're using the date expects 1-indexed values.
    - After 7.0.1, PKSM will return the current date if the config value is `0`.
