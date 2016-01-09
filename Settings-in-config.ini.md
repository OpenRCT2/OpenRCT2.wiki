`config.ini` is the main configuration file for OpenRCT2. It is divided into sections. Most options can be changed in-game, however some must be changed directly. Any plain text editor will work (Notepad, Notepad++, vim, ect.). Values are case-sensitive. Illegal values will be reset to default on next launch.

## [general]
|option|legal values|default|description|
|------|------------|-------|-----------|
|`always_show_gridlines`|`true`, `false`|`false`|Whether or not to show the gridlines for each tile|
|`autosave`|`0` (every week), `1` (every 2 weeks), `2` (every month), `3` (every 4 months), `4` (every year),  `5` (never)|`2`|How often OpenRCT2 automatically saves. Will be saved as `autosave.sv6` (cannot be changed currrently)|
|`confirmation_prompt`|`0` (false), `1` (true)|`0`|Show confirmation prompts, regardless of changes to scenario (typically, RCT2 only prompts if there have been changes). Also adds a prompt before closing the game.|
|`construction_marker_colour`|`0` (white), `1` (translucent)|`0`|Changes the color of the construction marker.|
|`currency_format`|`GBP`, `USD`, `FRF`, `DEM`, `JPY`, `ESP`, `ITL`, `NLG`, `SEK`, `EUR`|`USD`|Changes what currency format is used. Purely visual, there is no exchange rate implementation.|
|`edge_scrolling`|`true`, `false`|`true`|Whether or not the screen scrolls when the mouse is at the edge of the window|
|`fullscreen_mode`|`0` (windowed), `1` (fullscreen, uses `fullscreen_height` and `fullscreen_width`), `2` (fullscreen, uses desktop resolution)|`0`|Whether or not the game is windowed or fullscreen, and which fullscreen mode to use|
|`fullscreen_height`|any positive integer in pixels|native desktop resolution height (e.g. `1080` for 1920x1080)|Controls vertical size of game in fullscreen mode|
|`fullscreen_width`|any positive integer in pixels|native desktop resolution width (e.g. `1920` for 1920x1080)|Controls horizontal size of game in fullscreen mode|
|`game_path`|full path to the RCT2 installation|varies|The full path to where the original `rct2.exe` is located. This should never be changed unless you know what you're doing.|
|`landscape_smoothing`|`true`, `false`|`true`|Whether or not the transitions between two different land types should be "smoothed"|
|`language`|`en-GB`, `en-US`, `de-DE`, `nl-NL`, `fr-FR`, `hu-HU`, `pl-PL`, `es-ES`, `sv-SE`, `it-IT`, `pt-BR`, `zh-Hant`, `zh-Hans`, `fi-FI`|`en-US`|Changes what language is used|
|`measurement_format`|`IMPERIAL`, `METRIC`|`IMPERIAL`|Changes what measurement format is used for distances, speed, etc.|
|`play_intro`|`true`, `false`|`false`|Whether or not to play the intro movie|
|`save_plugin_data`|`true`, `false`|`false`|Whether or not to save custom object data in scenarios and save games. If a player opens a scenario with custom object data that they do not have, and that object is embedded in the scenario file, the game will automatically install it for them.|
|`debugging_tools`|`true`, `false`|`false`|Whether or not to enable debugging tools|
|`screenshot_format`|`PNG`, `BMP`|`PNG`|What format to save screenshots in. You should typically not need to change this.|
|`show_height_as_units`|`true`, `false`|`false`|Whether or not to show height as either generic units or in whatever format is specified by `measurement_format`|
|`temperature_format`|`FAHRENHEIT`, `CELSIUS`|`FAHRENHEIT`|Changes what format the temperature is displayed in|
|`window_height`|any positive integer in pixels|`480`|Controls vertical size of game in windowed mode|
|`window_snap_proximity`|`0` (disabled), any positive integer in pixels|`5`|Determines if in-game windows snap to each other, and if so at what distance|
|`window_width`|any positive integer in pixels|`640`|Controls horizontal size of game in windowed mode|
|`hardware_display`|`true`, `false`|`false`|Whether or not to use the GPU for graphics instead of the CPU|
|`uncap_fps`|`true`, `false`|`false`|Whether or not to limit the FPS|
|`test_unfinished_tracks`|`true`, `false`|`false`|Whether or not to allow testing of incomplete circuits. Does not work when the coaster is in block section mode.|
|`no_test_crashes`|`true`, `false`|`false`|Whether or not trains will crash while the coaster is in test mode|
|`date_format`|`DD/MM/YY`, `MM/DD/YY`|`DD/MM/YY`|Changes what date format is used|
|`auto_staff`|`true`, `false`|`false`|Whether or not to automatically place newly hired staff members|
|`handymen_mow_default`|`true`, `false`|`false`|Whether or not to make newly hired handymen mow grass by default|
|`last_run_version`|the last OpenRCT2 version|any string, in double quotes|Stores the last known version of OpenRCT2|
|`title_sequence`|`3` (RCT2), `4` (OpenRCT2)|`4`|The park sequence to use on the title screen|
|`invert_viewport_drag`|`false`, `true`|`false`|Whether or not to invert mouse dragging of the viewport|
|`load_save_sort`|`0` (name, ascending), `1` (name, descending), `2` (date, ascending), `3` (date, descending)|`0`|The sorting order to use in the native load/save dialogs|
|`minimize_fullscreen_focus_loss`|`true`, `false`|`true`|Whether or not to minimize the game if focus is lost while in fullscreen mode|
|`day_night_cycle`|`true`, `false`|`false`|Whether or not to cycle between day and night. Doesn't seem to do anything yet.|
|`upper_case_banners`|`true`, `false`|`false`|Whether or not to display banners in uppercase, like in RCT1|
|`allow_loading_with_incorrect_checksum`|`true`, `false`|`false`|Whether or not to allow OpenRCT2 to load files that have incorrect checksum values. Required for opening files from RCT2 Mini Game|
|`steam_overlay_pause`|`true`, `false`|`true`|Whether or not to pause the game if OpenRCT2 detects Steam's overlay open|
|`window_scale`|any positive number, in 0.25 increments|`1.00`|The amount to scale the game by. Most useful when playing in extreme resolutions.|
|`show_fps`|`true`, `false`|`false`|Whether or not the show the FPS in-game|
|`trap_cursor`|`true`, `false`|`false`|Whether or not to keep the cursor in the window|
|`auto_open_shops`|`true`, `false`|`false`|Whether or not to automatically open shops and stalls|
|`scenario_select_mode`|`0` (difficulty level), `1` (source game)|`1`|Determines whether to sort scenarios into tabs by their difficulty (RCT2 behavior) or their source game (RCT1 behavior)|
|`scenario_unlocking_behavior`|`true`, `false`|`true`|Whether or not to enable scenario unlocking (RCT1 behavior)|
|`scenario_hide_mega_park`|`true`, `false`|`true`|Whether or not to hide Mega Park|

## [interface]
|option|legal values|default|description|
|------|------------|-------|-----------|
|`toolbar_show_finances`|`true`, `false`|`false`|Whether or not to show a separate button for the finance window in the toolbar|
|`toolbar_show_research`|`true`, `false`|`true`|Whether or not to show a separate button for the research and development window in the toolbar|
|`toolbar_show_cheats`|`true`, `false`|`false`|Whether or not to show a separate button for the cheat window in the toolbar|
|`toolbar_show_news`|`true`, `false`|`false`|Whether or not to show a separate button for the recent news window in the toolbar|
|`select_by_track_type`|`true`, `false`|`false`|Whether or not to allow switching train type on roller coasters that share the same track type (like in RCT1)|
|`console_small_font`|`true`, `false`|`false`|If enabled, the in-game console will use a different font in place of the standard RCT font|
|`current_theme`|`"*RCT2"`, `"*RCT1"`, the name of a custom theme, in quotes|`"*RCT2"`|Controls what color scheme is used for the GUI|
|`current_title_sequence`|`"*OPENRCT2"`, `"*RCT2"`, the name of a custom sequence, in quotes|`"*OPENRCT2"`|Controls what color scheme is used for the GUI|
|`object_selection_filter_flags`|varies|`2031`|Stores the flags for the filters in the object selection window|

## [sound]
|option|legal values|default|description|
|------|------------|-------|-----------|
|`title_music`|`0` (disabled), `1` (RCT1 theme), `2` (RCT2 theme), `3` (random)|`2`|What music to use on the main menu. `1` and `3` require that you copy `data\css17.dat` from your RCT1 installation to `data\css50.dat` in your RCT2 installation.|
|`sound`|`true`, `false`|`true`|Whether or not to play game sounds and music|
|`ride_music`|`true`, `false`|`true`|Whether or not to play ride music|
|`audio_focus`|`true`, `false`|`false`|Whether or not to mute the game if the window loses focus|
|`master_volume`|any integer between 0 and 100|`100`|Controls the master volume of the game|
|`music_volume`|any integer between 0 and 100|`100`|Controls the volume of music in-game|
|`audio_device`|`""`, the name of a audio device on your computer, in quotes|`""` (Default sound device)|The name of the audio device on your computer that OpenRCT2 will use|

## [cheat]
|option|legal values|default|description|
|------|------------|-------|-----------|
|`fast_lift_hill`|`true`, `false`|`false`|Whether or not to allow setting lift hill speeds past the normal limit (up to 255)|
|`disable_brakes_failure`|`true`, `false`|`false`|Whether or not to disable station brake failures and brake failures|
|`disable_all_breakdowns`|`true`, `false`|`false`|Whether or not to disable all ride breakdowns|
|`unlock_all_prices`|`true`, `false`|`false`|Whether or not to allow setting both an entrance fee and fee per ride|
|`build_in_pause_mode`|`true`, `false`|`false`|Whether or not to allow building while the game is paused. Note that not all construction code is handled by OpenRCT2 yet, so some things won't work|
|`ignore_ride_intensity`|`true`, `false`|`false`|Whether or not guests ignore a ride's intensity and nausea ratings|
|`disable_vandalism`|`true`, `false`|`false`|Whether or not to disable guest vandalism|

##[twitch]
|option|legal values|default|description|
|------|------------|-------|-----------|
|`channel`|any valid TwitchTV channel name, in quotes|`""` (empty string)|The name of the TwitchTV channel that will be used for Twitch integration|
|`follower_peep_names`|`true`, `false`|`true`|Whether or not to name peeps after channel followers|
|`follower_peep_tracking`|`true`, `false`|`false`|Whether or not to automatically track peeps that are channel followers|
|`chat_peep_names`|`true`, `false`|`true`|Whether or not to name peeps after users in channel chat|
|`chat_peep_tracking`|`true`, `false`|`true`|Whether or not to automatically track peeps that are in channel chat|
|`news`|`true`, `false`|`false`|Whether or not to display in-game news items from channel chat that start with "!news"|

##[network]
|option|legal values|default|description|
|------|------------|-------|-----------|
|`player_name`|any string, in quotes|`"Player"`|The name of the player for multiplayer|
|`default_port`|any integer between 1 and 65535|`11753`|The port to use for multiplayer servers|
|`stay_connected`|`true`, `false`|`false`|Whether or not to stay connected to a multiplayer server, even if an error/desync occurs|
|`advertise`|`true`, `false`|`false`|Whether or not to broadcast the server status on the local network (?)|
|`maxplayers`|any positive integer greater than or equal to 1|`16`|The maximum number of clients that can connect|
|`server_name`|any string, in double quotes|`"Server"`|The name of the server|
|`server_description`|any string, in double quotes|`""`|The description of the server|
|`master_server_url`|any string, in double quotes|`""`|The address of the master server|
|`provider_name`|any string, in double quotes|`""`|The name of the server operator (?)|
|`provider_email`|any string, in double quotes|`""`|The email of the server operator (?)|
|`provider_website`|any string, in double quotes|`""`|The website address of the server operator (?)|

##[notifications]
|option|legal values|default|description|
|------|------------|-------|-----------|
|`park_award`|`true`, `false`|`true`|Whether or not to show notifications for park awards|
|`park_marketing_campaign_finished`|`true`, `false`|`true`|Whether or not to show notifications for finished park campaign|
|`park_warnings`|`true`, `false`|`true`|Whether or not to show notifications for warnings about the park|
|`park_rating_warnings`|`true`, `false`|`true`|Whether or not to show notifications for warnings about the park rating|
|`ride_broken_down`|`true`, `false`|`true`|Whether or not to show notifications for ride breakdowns|
|`ride_crashed`|`true`, `false`|`true`|Whether or not to show notifications for ride crashes|
|`ride_warnings`|`true`, `false`|`true`|Whether or not to show notifications for warnings about rides|
|`ride_researched`|`true`, `false`|`true`|Whether or not to show notifications for researched rides and attractions|
|`guest_warnings`|`true`, `false`|`true`|Whether or not to show notifications for warnings about guests|
|`guest_lost`|`true`, `false`|`false`|Whether or not to show notifications for lost or stuck guests (RCT1 behavior)|
|`guest_entered_left_park`|`true`, `false`|`true`|Whether or not to show notifications for watched guests entering or leaving the park|
|`guest_queuing_for_ride`|`true`, `false`|`true`|Whether or not to show notifications for watched guests entering a ride's queue|
|`guest_on_ride`|`true`, `false`|`true`|Whether or not to show notifications for watched guests getting on a ride|
|`guest_left_ride`|`true`, `false`|`true`|Whether or not to show notifications for watched guests leaving a ride|
|`guest_bought_item`|`true`, `false`|`true`|Whether or not to show notifications for watched guests buying an item|
|`guest_used_facility`|`true`, `false`|`true`|Whether or not to show notifications for watched guests using facilities|
|`guest_died`|`true`, `false`|`true`|Whether or not to show notifications for dead guests|