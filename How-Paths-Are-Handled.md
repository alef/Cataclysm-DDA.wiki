```
 cata_path::root_path {
 base ←
```
_Base path for all game data subdirectories_
`--basepath <dir>` calls `PATH_INFO::init_base_path(dir); set_standard_filenames()`<br/>
`#if defined(PREFIX)` calls `PATH_INFO::init_base_path(PREFIX)`
```
 ...
 config
 data  ←
```
_Sub directory from which game data is loaded_
`--datadir <dir>` calls `PATH_INFO::set_datadir(<dir>)`<br/>
`#if defined(DATA_DIR_PREFIX)` appends to `datadir`
 * `basepath + "share/cataclysm-dda"`<br/>
 * else, `basepath + "data/"`
```
 ...
 memorial
 save
 user ←
```
_Base path for user-overrides to files from the ./data directory and named below_
`--userdir <dir>` calls `PATH_INFO::init_user_dir(); set_standard_filenames()`
```
 ...
 unknown
 }
```