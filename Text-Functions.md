```c
char* i18n_species(int species);
```
Translates the National Dex number of a species into it's name in the user's language
- This string ***SHOULD NOT*** be freed or edited! It is a direct pointer to where it is stored in PKSM, so freeing/editing it will result in terrible things happening

## Format Conversion
Due to the different generations storing strings in different formats, a few utility functions have been provided for working with strings.

For working with strings in a save file, see the documentation on `sav_get_string` and `sav_set_string` in [Save Access Functions](Save-Access-Functions).

For working with OT name and nickname strings on a Pokémon, see the documentation on `pkx_get_value` and `pkx_set_value` in [PKX Editing Functions](PKX-Editing-Functions).

```c
char* utf16_to_utf8(char* data);
char* utf8_to_utf16(char* data);
```
Converts strings between UTF8 (like OT is stored in config) and UTF16 (like OT is stored in save files)
- returned strings must be manually freed
