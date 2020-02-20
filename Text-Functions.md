```c
char* i18n_species(int species);
```
Translates the National Dex number of a species into it's name in the user's language
- This string ***SHOULD NOT*** be freed or edited! It is a direct pointer to where it is stored in PKSM, so freeing/editing it will result in terrible things happening


```c
char* utf16_to_utf8(char* data);
char* utf8_to_utf16(char* data);
```
Converts strings between UTF8 (like OT is stored in config) and UTF16 (like OT is stored in save files)
- returned strings must be manually freed
