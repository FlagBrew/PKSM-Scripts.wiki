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


## Deprecated
These functions exist in PKSM's scripting API in versions up to 7.0.1, but are removed from later versions.

```c
unsigned short* string_to_gen_4(char* string);
```
Converts a UTF-8 terminated string to the map that Generation 4 games expect. The returned array must be manually freed

- NOTE: Gen 4 games 0xFFFF terminate strings! If the returned value is longer than you need, you will need to place a 0xFFFF character in the place that a null terminator would normally go!

```c
int g4_strlen(unsigned short* string);
```
Returns the size of the passed-in G4 string, not including the null terminator
