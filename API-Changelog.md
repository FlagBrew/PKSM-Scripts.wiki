This page lists scripting API changes categorized by their associated PKSM release
If you are trying to develop a script and need/want access to functions listed under `Nightly`, either build PKSM yourself or join [our Discord](https://discord.gg/bGKEyfY) and ping @piepie62 (piepie62#3412) with an upload of your current version as proof that you are actually developing.

### Nightly
These changes have been made to PKSM (as of the latest commits) but have not yet appeared in a public release

- [`40f416c`](https://github.com/FlagBrew/PKSM/commit/40f416cb62950e169a721f0dbc8fcba648d4410a) Changed: `pkx_encrypt` and `pkx_decrypt` now have an isParty argument
- [`8f40c69`](https://github.com/FlagBrew/PKSM/commit/8f40c697f00f443fdcb9535bdfccf658add3dcbf) Added: `sav_get_string`
- [`8f40c69`](https://github.com/FlagBrew/PKSM/commit/8f40c697f00f443fdcb9535bdfccf658add3dcbf) Removed: `string_to_gen_4`
- [`8f40c69`](https://github.com/FlagBrew/PKSM/commit/8f40c697f00f443fdcb9535bdfccf658add3dcbf) Removed: `g4_strlen`
- [`9a76e1b`](https://github.com/FlagBrew/PKSM/commit/9a76e1b0c26ae71c36ab94ad4a056e538dce5276) Changed: `gui_warn` and `gui_choice` now take only 1 string argument instead of 2
- [`45ab442`](https://github.com/FlagBrew/PKSM/commit/45ab442194a8f2accdef0fbe6820470cfe78ebd0) Changed: `cfg_default_day`, `cfg_default_month`, and `cfg_default_year` now return current date instead of 0 if config is set to 0
- [`fe6a5c5`](https://github.com/FlagBrew/PKSM/commit/fe6a5c545fd90b836c673bf98d15f4141d91123d) Added: `bank_get_size`
- [`fe6a5c5`](https://github.com/FlagBrew/PKSM/commit/fe6a5c545fd90b836c673bf98d15f4141d91123d) Added: `bank_select`
- [`fe6a5c5`](https://github.com/FlagBrew/PKSM/commit/fe6a5c545fd90b836c673bf98d15f4141d91123d) Added: `bank_get_pkx`
- [`e6b4e69`](https://github.com/FlagBrew/PKSM/commit/e6b4e692aadf23ae31241002ffff34307801b52a) Fixed: `party_inject_pkx` now updates the dex in LGPE
- [`70feeef`](https://github.com/FlagBrew/PKSM/commit/70feeef0fbc78c4c46bde77dd5023526f63fbf44) Added: `sav_check_value`
- [`70feeef`](https://github.com/FlagBrew/PKSM/commit/70feeef0fbc78c4c46bde77dd5023526f63fbf44) Changed: some enum values removed from `sav_get_max`
- [`2e4020e`](https://github.com/FlagBrew/PKSM/commit/2e4020e2cfce7ed6834b113d4b3841cc0ed6b1d8) Added: function pointers should now work
- [`285237c`](https://github.com/FlagBrew/PKSM/commit/285237cd182c9a3a2ab87d862fab69bf00c89c66) Changed: `argv[0]` is now a proper pointer to save data instead of a string containing the integer value of said pointer
- [`da890ce`](https://github.com/FlagBrew/PKSM/commit/da890ce2b05dd7eb72d8a520a50efed9d4d3adbe) Added: `sav_inject_wcx`
- [`da890ce`](https://github.com/FlagBrew/PKSM/commit/da890ce2b05dd7eb72d8a520a50efed9d4d3adbe) Added: `sav_wcx_free_slot`
- [`740140a`](https://github.com/FlagBrew/PKSM/commit/740140a0604c62285ee0abe62b7789f2b0ed982c) Added: `strcasecmp` to <string.h>
- [`740140a`](https://github.com/FlagBrew/PKSM/commit/740140a0604c62285ee0abe62b7789f2b0ed982c) Added: `strncasecmp` to <string.h>


### v7.0.0
- Added: `sav_get_value`
- Added: `sav_get_max`
- Added: `sav_set_string`
- Added: `delete_directory`
- Added: `pkx_box_size`
- Added: `pkx_party_size`
- Added: `pkx_generate`
- Added: `pkx_is_valid`
- Added: `pkx_set_value`
- Added: `pkx_get_value`
- Added: `string_to_gen_4`
- Added: `g4_strlen`
- Added: `enum PKX_FIELD`
- Added: `enum SAV_FIELD`
- Added: `enum SAV_MAX_FIELD`
- Added: `enum Pouch`
- Fixed: `gui_keyboard` now properly accounts for size difference between UTF-8 and UFT-16
- Fixed: `sav_inject_pkx` and `party_inject_pkx` now update dex
- Changed: `sav_inject_pkx` now requires a new `int doTradeEdits` argument
- Changed: `gui_numpad` now uses an `unsigned int` for `out`
- Changed: `cfg_default_tid` and `cfg_default_sid` now return an `int` rather than an `unsigned int`


### v6.2.0
- Added: `party_inject_pkx`
- Added: `pkx_encrypt`
- Added: `pkx_decrypt`
- Added: `utf16_to_utf8`
- Added: `utf8_to_utf16`
- Changed: `gui_boxes` now requires a new `int doCrypt` argument
- Removed: `sav_inject_ekx`


### v6.1.1
- Added: `i18n_species`
- Fixed: `gui_numpad` now returns the correct number when entering the max number of requested digits


### v6.1.0
- Added: `gui_boxes`
- Added: `sav_get_pkx`
- Added: `bank_inject_pkx`
- Added: `party_get_pkx`
- Added: `net_ip`
- Added: `net_tcp_receiver`
- Added: `net_tcp_sender`
- Added: `net_udp_receiver`


### v6.0.0
- Added: C language interpreter (picoC)
- Added: `gui_choice`
- Added: `gui_warn`
- Added: `gui_menu_6x5`
- Added: `gui_menu_20x2`
- Added: `gui_keyboard`
- Added: `gui_numpad`
- Added: `sav_sbo`
- Added: `sav_gbo`
- Added: `sav_box_decrypt`
- Added: `sav_box_encrypt`
- Added: `sav_inject_pkx`
- Added: `sav_inject_ekx`
- Added: `current_directory`
- Added: `read_directory`
- Added: `cfg_default_ot`
- Added: `cfg_default_tid`
- Added: `cfg_default_sid`
- Added: `cfg_default_day`
- Added: `cfg_default_month`
- Added: `cfg_default_year`
- Added: `struct pkx`
- Added: `enum Generation`
- Added: `struct directory`
