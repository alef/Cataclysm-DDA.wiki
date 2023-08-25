# Main
<details>
<summary>--help</summary>

```
Command line parameters:
--seed <string of letters and or numbers>
    Sets the random number generator's seed value
--jsonverify
    Checks the CDDA json files
--check-mods [modΓÇª]
    Checks the json files belonging to given CDDA mod
--dump-stats <what> [mode = TSV] [optsΓÇª]
    Dumps item stats
--world <name>
    Load world
--basepath <path>
    Base path for all game data subdirectories
--datadir <directory name>
    Sub directory from which game data is loaded
--autopickupfile <filename>
    Name of the autopickup options file within the configdir
--motdfile <filename>
    Name of the message of the day file within the motd directory

Accessibility
--disable-ascii-art
    Disable aesthetic ascii art in menus and descriptions.

Map sharing
--shared
    Activates the map-sharing mode
--username <name>
    Instructs map-sharing code to use this name for your character.
--addadmin <username>
    Instructs map-sharing code to use this name for your character and give you access to the cheat functions.
--adddebugger <username>
    Informs map-sharing code that you're running inside a debugger
--competitive
    Instructs map-sharing code to disable access to the in-game cheat functions
--worldmenu
    Enables the world menu in the map-sharing code

User directories
--userdir <path>
    Base path for user-overrides to files from the ./data directory and named below
--savedir <directory name>
    Subdirectory for game saves
--configdir <directory name>
    Subdirectory for game configuration
--memorialdir <directory name>
    Subdirectory for memorials
--optionfile <filename>
    Name of the options file within the configdir
--keymapfile <filename>
    Name of the keymap file within the configdir
```
</details>

# Test
<details>
<summary>--help</summary>

```
Catch v2.13.7
usage:
  Cataclysm-test-vcpkg-static-Debug-x64.exe [<test name|pattern|tags> ... ] options

where options are:
  -?, -h, --help                            display usage information
  -l, --list-tests                          list all/matching test cases
  -t, --list-tags                           list all/matching tags
  -s, --success                             include successful tests in
                                            output
  -b, --break                               break into debugger on failure
  -e, --nothrow                             skip exception tests
  -i, --invisibles                          show invisibles (tabs, newlines)
  -o, --out <filename>                      output filename
  -r, --reporter <name>                     reporter to use (defaults to
                                            console)
  -n, --name <name>                         suite name
  -a, --abort                               abort at first failure
  -x, --abortx <no. failures>               abort after x failures
  -w, --warn <warning name>                 enable warnings
  -d, --durations <yes|no>                  show test durations
  -D, --min-duration <seconds>              show test durations for tests
                                            taking at least the given number
                                            of seconds
  -f, --input-file <filename>               load test names to run from a
                                            file
  -#, --filenames-as-tags                   adds a tag for the filename
  -c, --section <section name>              specify section to run
  -v, --verbosity <quiet|normal|high>       set output verbosity
  --list-test-names-only                    list all/matching test cases
                                            names only
  --list-reporters                          list all reporters
  --order <decl|lex|rand>                   test case order (defaults to
                                            decl)
  --rng-seed <'time'|number>                set a specific seed for random
                                            numbers
  --use-colour <yes|no>                     should output be colourised
  --libidentify                             report name and version according
                                            to libidentify standard
  --wait-for-keypress <never|start|exit     waits for a keypress before
  |both>                                    exiting
  --benchmark-samples <samples>             number of samples to collect
                                            (default: 100)
  --benchmark-resamples <resamples>         number of resamples for the
                                            bootstrap (default: 100000)
  --benchmark-confidence-interval           confidence interval for the
  <confidence interval>                     bootstrap (between 0 and 1,
                                            default: 0.95)
  --benchmark-no-analysis                   perform only measurements; do not
                                            perform any analysis
  --benchmark-warmup-time                   amount of time in milliseconds
  <benchmarkWarmupTime>                     spent on warming up each test
                                            (default: 100)

For more detailed usage please see the project docs

CataclysmDDA specific options:
  --mods=<mod1,mod2,ΓÇª>         Loads the list of mods before executing tests.
  --user-dir=<dir>             Set user dir (where test world will be created).
  -D, --drop-world             Don't save the world on test failure.
  --option_overrides=n:v[,ΓÇª]   Name-value pairs of game options for tests.
                               (overrides config/options.json values)
  --error-format=<value>       Format of error messages.  Possible values are:
                                   human-readable (default)
                                   github-action
```
</details>

<details>
<summary>--list-tests</summary>

```
All available test cases:
  act_multiple_construction
      [activities][construction][zones]
  npc_act_multiple_construction
      [activities][construction][npc][zones]
  place_active_item_at_various_coordinates
      [item]
  active_items_processed_regularly
      [active_item]
  activity_counter_from_1_to_300
      [activity_tracker]
  activity_tracker_from_300_to_1
      [activity_tracker]
  activity_tracker_constant_value
      [activity_tracker]
  activity_tracker_intermittent_values
      [activity_tracker]
  activity_tracker_string_representation
      [activity_tracker]
  hardcoded and json addictions
      [addiction]
  check caffeine addiction effects
      [addiction]
  check nicotine addiction effects
      [addiction]
  check alcohol addiction effects
      [addiction]
  check diazepam addiction effects
      [addiction]
  check opiate addiction effects
      [addiction]
  check amphetamine addiction effects
      [addiction]
  check cocaine addiction effects
      [addiction]
  check crack addiction effects
      [addiction]
  check mutagen addiction effects
      [addiction]
  check marloss addiction effects
      [addiction]
  find_cycles_small
  find_cycles
  ammo_set items with MAGAZINE pockets
      [ammo][ammo_set][magazine]
  ammo_set items with MAGAZINE_WELL pockets with magazine
      [ammo][ammo_set][magazine]
  ammo_set items with MAGAZINE_WELL pockets without magazine
      [ammo][ammo_set][magazine]
  ammo_set items with CONTAINER pockets
      [ammo][ammo_set][magazine]
  ammo types
      [ammo][ammo_types]
  ammo default
      [ammo][ammo_default]
  barrel test
      [ammo][weapon]
  archery_damage_thresholds
      [archery][balance]
  battery tool mod test
      [battery][mod]
  battery and tool properties
      [battery][properties][tool]
  installing battery in tool
      [battery][install][tool]
  behavior_tree
      [behavior]
  check_npc_behavior_tree
      [behavior][npc]
  check_monster_behavior_tree_locust
      [behavior][monster]
  check_monster_behavior_tree_shoggoth
      [behavior][monster]
  check_monster_behavior_tree_theoretical_corpse_eater
      [behavior][monster]
  check_monster_behavior_tree_theoretical_absorb
      [behavior][monster]
  Bionic power capacity
      [bionics][power]
  bionic UIDs
      [bionics]
  bionic weapons
      [bionics][item][weapon]
  included bionics
      [bionics]
  fueled bionics
      [bionics][item]
  time_duration_to_string
      [calendar]
  time_duration_to_string_eternal_season
      [calendar]
  base cardio
      [base][cardio]
  cardio is and isn't affected by certain traits
      [cardio][traits]
  cardio affects stamina regeneration
      [cardio][stamina]
  cardio affects weariness
      [cardio][weariness]
  cardio is affected by activity level each day
      [activity][cardio]
  cardio isn't affected by character height
      [cardio][height]
  cardio is affected by character weight
      [cardio][weight]
  cardio is affected by character health
      [cardio][health]
  cardio is affected by athletics skill
      [athletics][cardio]
  cartesian_product
  string_starts_with
      [utility]
  string_ends_with
      [utility]
  string_ends_with_season_suffix
      [utility]
  divide_round_up
      [utility]
  divide_round_up_units
      [utility]
  erase_if
      [utility]
  equal_ignoring_elements
      [utility]
  map_without_keys
      [filter][map]
  check_debug_menu_string_methods
      [debug_menu]
  lcmatch
      [utility]
  variant_construction
      [variant]
  variant_copy_move
      [variant]
  variant_type_name_round_trip
      [variant]
  variant_default_constructor
      [variant]
  variant_serialization
      [variant]
  variant_deserialization
      [variant]
  variant_from_string
  variant_type_for
      [variant]
  variant_is_valid
      [variant]
  utf8_width
      [catacharset]
  utf8_display_split
      [catacharset]
  base64
      [catacharset]
  utf8_to_wstr
      [catacharset]
  wstr_to_utf8
      [catacharset]
  localized_compare
      [catacharset]
  u32_to_lowercase
      [catacharset]
  remove_accent
      [catacharset]
  utf8_view
      [catacharset]
  body mass index determines weight description
      [biometrics][bmi][weight]
  stored kcal ratio influences body mass index
      [biometrics][bmi][kcal]
  body mass index determines maximum healthiness
      [biometrics][bmi][max]
  character height should increase with their body size
      [biometrics][height][mutation]
  default character (175 cm) bodyweights at various BMIs
      [biometrics][bodyweight]
  character's weight should increase with their body size and BMI
      [biometrics][bodyweight][mutation]
  riding various creatures at various sizes
      [avatar][bodyweight]
  activity levels and calories in daily diary
      [activity][avatar][biometrics][diary]
  mutations may affect character metabolic rate
      [biometrics][metabolism]
  basal metabolic rate with various size and metabolism
      [biometrics][bmr]
  body mass effect on speed
      [bmi][speed]
  cannot eat non-comestible
      [can_eat][edible_rating][nonfood][will_eat]
  cannot eat dirty food
      [can_eat][dirty][edible_rating]
  who can eat while underwater
      [can_eat][edible_rating][underwater]
  when frozen food can be eaten
      [can_eat][edible_rating][frozen]
  who can eat inedible animal food
      [animal][can_eat][edible_rating][inedible]
  what herbivores can eat
      [can_eat][edible_rating][herbivore]
  what carnivores can eat
      [can_eat][carnivore][edible_rating]
  what you can eat with a mycus dependency
      [can_eat][edible_rating][mycus]
  what you can drink with a proboscis
      [can_eat][edible_rating][proboscis]
  can eat with nausea
      [edible_rating][nausea][will_eat]
  can eat with allergies
      [allergy][edible_rating][will_eat]
  who will eat rotten food
      [edible_rating][rotten][will_eat]
  who will eat cooked human flesh
      [cannibal][edible_rating][will_eat]
  character body part exposure
      [bodypart][char][exposure]
  baseline healing rate with no healing traits
      [baseline][heal]
  traits and mutations affecting healing rate
      [heal][mutation][trait]
  health effects on healing rate
      [heal][health]
  healing_rate_medicine with bandages and/or disinfectant
      [bandage][disinfect][heal]
  light and fine_detail_vision_mod
      [character][light][sight][vision]
  character sight limits
      [character][sight][vision]
  ursine vision
      [character][ursine][vision]
  stamina movement cost modifier
      [cost][stamina]
  modify character stamina
      [modify][stamina]
  stamina burn for movement
      [burn][move][stamina]
  burning stamina when overburdened may cause pain
      [burn][pain][stamina]
  stamina regeneration rate
      [regen][stamina][update]
  stamina regen in different movement modes
      [mode][regen][stamina][update]
  stamina regen with mouth encumbrance
      [encumbrance][regen][stamina][update]
  suffering from albinism
      [albino][char][suffer]
  suffering from sunburn
      [char][suffer][sunburn]
  suffering from asphyxiation
      [char][oxygen][suffer]
  char_validity_check
  Basic limb score test
      [character][encumbrance]
  Basic character modifier test
      [character][encumbrance]
  Body part armor vs. damage
      [character]
  Mutation armor vs. damage
      [character][mutation]
  Multi-limbscore modifiers
      [character]
  Slip prevention modifier / weighted-list multi-score modifiers
      [character]
  Weighted limb types
      [character]
  zone unloading ammo belts
      [activities][ammo_belt][items][unload][zones]
  zone sorting comestibles 
      [activities][food][items][zones]
  colony basics
      [colony]
  colony insert and erase
      [colony]
  colony range erase
      [colony]
  colony sort
      [colony]
  colony insertion methods
      [colony]
  colony perfect forwarding
      [colony]
  colony emplace
      [colony]
  colony group size and capacity
      [colony]
  colony splice
      [colony]
  comestible_health_bounds
      [comestible]
  recipe_permutations
      [recipe]
  cooked_veggies_get_correct_calorie_prediction
      [recipe]
  effective food volume and satiety
      [character][food][satiety]
  food satiety bar
      [character][food][satiety]
  walls should be unconnected without nearby walls
      [connects][multitile]
  walls should connect to walls as end pieces
      [connects][multitile]
  walls should connect to walls as corners
      [connects][multitile]
  walls should connect to walls as edges
      [connects][multitile]
  walls should connect to walls as t-connections and fully
      [connects][multitile]
  windows should connect to walls and rotate to indoor floor
      [multitile][rotates]
  unconnected windows rotate to indoor floor
      [multitile][rotates]
  characters with no mutations take at least 1 second to consume comestibles
      [character][food][item][time]
  coordinate_strings
      [coords][point]
  coordinate_operations
      [coords][point]
  coordinate_comparison
      [coords][point]
  coordinate_hash
      [coords][point]
  coordinate_conversion_consistency
      [coords][point]
  combine_is_opposite_of_remain
      [coords][point]
  coord_point_distances
      [coords][point]
  coord_point_midpoint
      [coords][point]
  Infections from filthy clothing
      [coverage]
  Melee coverage vs. melee damage
      [coverage][damage][melee]
  Ranged coverage vs. bullet
      [coverage][ranged]
  Proportional armor material resistances
      [material]
  Ghost ablative vest
      [coverage]
  recipe_subset
  available_recipes
      [recipes]
  proficiency_gain_short_crafts
      [crafting][proficiency]
  proficiency_gain_long_craft
      [crafting][proficiency]
  crafting_failure_rates_match_calculated
      [crafting][random]
  UPS shows as a crafting component
      [crafting][ups]
  UPS modded tools
      [crafting][ups]
  tools use charge to craft
      [charge][crafting]
  tool_use
      [crafting][tool]
  broken component
      [component][crafting]
  total crafting time with or without interruption
      [crafting][resume][time]
  crafting_skill_gain
      [crafting][skill][slow]
  book_proficiency_mitigation
      [crafting][proficiency]
  partial_proficiency_mitigation
      [crafting][proficiency]
  prompt for liquid containers - crafting 1 makeshift funnel
      [crafting]
  prompt for liquid containers - batch crafting 3 makeshift funnels
      [crafting]
  Unloading non-empty components
      [crafting]
  Warn when using favorited component
      [crafting]
  recipe byproducts and byproduct groups
      [crafting][recipes]
  tools with charges as components
      [crafting]
  recipes inherit rot of components properly
      [crafting][rot]
  character add_effect
      [add][character][creature][effect]
  monster add_effect
      [add][creature][effect][monster]
  remove_effect
      [creature][effect][remove]
  has_effect
      [creature][effect][has]
  has_effect_with_flag
      [creature][effect][flag][has]
  monster is_immune_effect
      [creature][effect][immune][monster]
  character is_immune_effect
      [character][creature][effect][immune]
  creature effect reistance
      [creature][effect][resist]
  creature_in_field
      [field][monster]
  Check distribution of attacks to body parts for attackers who can't attack
    upper limbs.
      [anatomy]
  Check distribution of attacks to body parts for attackers who can attack
    upper limbs.
      [anatomy]
  body_part_sorting_all
      [bodypart]
  body_part_sorting_main
      [bodypart]
  mtype_species_test
      [monster]
  cube_direction_add_om_direction
      [cube_direction]
  cube_direction_add_int
      [cube_direction]
  cube_direction_subtract_int
      [cube_direction]
  Damage indicator thresholds
      [damage_level][item]
  Degradation on spawned items
      [degradation][item]
  Items that get damaged gain degradation
      [degradation][item]
  Repairing degraded items
      [degradation][item]
  Repairing items with specific requirements
      [degradation][item]
  Gun repair with degradation
      [degradation][item]
  poisson_distribution
      [distribution]
  effect initialization test
      [effect][init]
  effect duration
      [duration][effect]
  effect intensity
      [effect][intensity]
  effect intensity removal
      [effect][intensity]
  max effective intensity
      [effect][intensity][max]
  effect decay
      [decay][effect]
  display short description
      [desc][effect]
  effect display and speed name may vary with intensity
      [disp_name][effect][intensity][speed_name]
  effect permanence
      [effect][permanent]
  effect body part
      [bodypart][effect]
  effect modifiers
      [effect][modifier]
  bleed_effect_attribution
      [bleed][effect][monster]
  Vitamin Effects
      [effect][vitamins]
  Death Effects
      [death][effect]
  effective damage per second
      [dps][effective]
  effective vs actual damage per second
      [!mayfail][actual][dps]
  accuracy increases success
      [accuracy][dps]
  expected weapon dps
      [dps][expected]
  worn enchantments
      [enchantments][items][worn]
  bionic enchantments
      [bionics][enchantments]
  mutation enchantments
      [enchantments][mutations]
  regular_clothing_encumbrance
      [encumbrance]
  plate_encumbrance
      [encumbrance]
  separate_layer_encumbrance
      [encumbrance]
  additional_pockets_encumbrance
      [encumbrance]
  out_of_order_encumbrance
      [encumbrance]
  same_layer_encumbrance
      [encumbrance]
  tiny_clothing
      [encumbrance]
  tiny_character
      [encumbrance]
  EOC_teleport
      [eoc]
  EOC_math_integration
      [eoc][math_parser]
  EOC_transform_radius
      [eoc][timed_event]
  EOC_transform_line
      [eoc][timed_event]
  EOC_activity_finish
      [eoc][timed_event]
  EOC_activity_ongoing
      [eoc][timed_event]
  construct_event
      [event]
  push_event_on_vector
      [event]
  notify_subscriber
      [event]
  send_event_through_bus
      [event]
  destroy_bus_before_subscriber
      [event]
  notify_subscriber_2
      [event]
  grenade_lethality_scaling_with_size
      [balance][explosion][grenade]
  grenade_lethality
      [balance][explosion][grenade][slow]
  grenade_vs_vehicle
      [balance][explosion][grenade]
  basic_price_check
      [npc][trade]
  faction_price_rules
      [factions][npc][trade]
  acid_field_expiry_on_map
      [field]
  field_expiry
      [field]
  firebugs
      [field]
  fd_acid falls down
      [field]
  fire spreading
      [!mayfail][field]
  fd_fire and fd_fire_vent test
      [field]
  wandering_field test
      [field]
  radioactive field
      [field]
  fungal haze test
      [field]
  player_in_field test
      [field][player]
  field API test
      [field]
  avatar does healing
      [activity][avatar][firstaid]
  npc does healing
      [activity][firstaid][npc]
  flat_set
      [flat_set]
  flat_set_ranged_operations
      [flat_set]
  reversed_flat_set_insertion
      [flat_set]
  flat_set_std_inserter
      [flat_set]
  flat_set_comparison
      [flat_set]
  flat_set_transparent_lookup
      [flat_set]
  focus
  fold-string
  fun for non-food
      [fun_for][nonfood]
  fun for food eaten while sick
      [food][fun_for][sick]
  fun for rotten food
      [food][fun_for][rotten]
  fun for cold food
      [cold][food][fun_for]
  fun for melted food
      [food][fun_for][melted]
  fun for cat food
      [cat][feline][food][fun_for]
  fun for dog food
      [dog][food][fun_for][lupine]
  fun for gourmand
      [food][fun_for][gourmand]
  fun for food eaten too often
      [food][fun_for][monotony]
  fun for bionic bio taste blocker
      [bionic][food][fun_for]
  Fuel energy
      [energy]
  doors should be able to open and close
      [gates]
  windows should be able to open and close
      [gates]
  doors and windows should make whoosh sound
      [gates]
  character should lose moves when opening or closing doors or windows
      [gates]
  generic_factory_insert_convert_valid
      [generic_factory]
  generic_factory_repeated_overwrite
      [generic_factory]
  generic_factory_repeated_invalidation
      [generic_factory]
  generic_factory_common_null_ids
      [generic_factory]
  generic_factory_version_wrapper
      [generic_factory]
  string_ids_comparison
      [generic_factory][string_id]
  Harvest drops from dissecting corpse
      [harvest]
  point_hash_distribution
      [hash]
  tripoint_hash_distribution
      [hash]
  healthy_lifestyle
      [health]
  unhealthy_lifestyle
      [health]
  mapdata_examine
  examine_bush
  auto pickup should recognize container content
      [autopickup][item]
  auto pickup should improve your life
      [autopickup][item]
  auto pickup should consider item rigidness and seal
      [autopickup][item]
  auto pickup should respect volume and weight limits
      [autopickup][item]
  auto pickup should consider item ownership
      [autopickup][item]
  auto pickup should not implicitly pickup corpses
      [autopickup][item]
  item_contents
  overflow on combine
      [item]
  overflow test
      [item]
  truncate_spawn_when_items_dont_fit
      [item_group]
  spill_when_items_dont_fit
      [item_group]
  spawn with default charges and with ammo
      [item_group]
  Item_modifier damages item
      [item_group]
  Item_modifier gun fouling
      [item_group]
  item_modifier modifies charges for item
      [item_group]
  Event-based item spawns do not spawn outside event
      [item_group]
  item_location_can_maintain_reference_despite_item_removal
      [item][item_location]
  item_location_doesnt_return_stale_map_item
      [item][item_location]
  item_in_container
      [item][item_location]
  putting items into inventory with put_in or i_add
      [inventory][pickup]
  pickup m4 with a rope in a hiking backpack
      [container][pickup]
  max item length
      [max_item_length][pocket]
  max item volume
      [max_item_volume][pocket]
  max container volume
      [max_contains_volume][pocket]
  magazine with ammo restriction
      [ammo_restriction][magazine][pocket]
  pocket with item flag restriction
      [flag_restriction][pocket]
  holster can contain one fitting item
      [holster][pocket]
  pockets containing liquids
      [liquid][pocket][watertight]
  pockets containing gases
      [airtight][gas][pocket]
  rigid and non-rigid or flexible pockets
      [flexible][pocket][rigid]
  corpse can contain anything
      [corpse][pocket]
  sealed containers
      [pocket][seal]
  when one pocket is better than another
      [better][pocket]
  best pocket in item contents
      [best][item][pocket]
  pocket favorites allow or restrict items
      [favorite][item][pocket]
  pocket favorites allow or restrict containers
      [favorite][item][pocket]
  character best pocket
      [best][character][pocket]
  guns and gunmods
      [gunmod][pocket]
  usb drives and software
      [pocket][software]
  picking up items respects pocket autoinsert settings
      [item][pocket]
  multipocket liquid transfer test
      [item][liquid][pocket]
  full wallet spawn test
      [item][pocket]
  best pocket for pocket-holster mix
      [item][pocket]
  item cannot contain contents it already has
      [item][pocket]
  Sawed off fits in large holster
      [item][pocket]
  bag with restrictions and nested bag doesn't fit too large items
      [item][pocket]
  pocket_leak
  correct amounts of an item spawn inside a container
      [item_spawn]
  casings_are_stackable
      [item]
  item_volume
      [item]
  simple_item_layers
      [item]
  gun_layer
      [item]
  stacking_cash_cards
      [item]
  stacking_over_time
      [item]
  liquids at different temperatures
      [combine][item][stack][temperature]
  item length sanity check
      [item]
  corpse length sanity check
      [item]
  items spawn in their default containers
      [item]
  item variables round-trip accurately
      [item]
  water affect items while swimming check
      [item][swimming][water]
  item_material_density_sanity_check
      [item]
  item_material_density_blacklist_is_pruned
      [item]
  armor_entry_consolidate_check
      [armor][item]
  module_inheritance
      [armor][item]
  rigid_armor_compliance
      [armor][item]
  rigid_splint_compliance
      [armor][item]
  item_single_type_contents
      [item]
  food with hidden effects
      [hidden][item][tname]
  items with a temperature flag
      [item][temperature][tname]
  wet item
      [item][tname][wet]
  filthy item
      [filthy][item][tname]
  diamond item
      [diamond][item][tname]
  truncated item name
      [item][tname][truncate]
  engine displacement volume
      [engine][item][tname]
  wheel diameter
      [item][tname][wheel]
  item health or damage bar
      [damage][health][item][tname]
  weapon fouling
      [dirt][fouling][item][tname]
  molle_vest_additional_pockets
      [item][tname]
  nested_items_tname
      [item][tname]
  item name pluralization
      [item][plural][type_name]
  custom named item
      [item][named][type_name]
  blood item
      [blood][item][type_name]
  corpse item
      [corpse][item][type_name]
  item volume and weight
      [iteminfo][volume][weight]
  item material, category, description
      [category][description][iteminfo][material]
  item owner
      [iteminfo][owner]
  item requirements
      [iteminfo][requirements]
  item contents
      [contents][iteminfo]
  med_info
      [iteminfo][med]
  item price and barter value
      [iteminfo][price]
  item rigidity
      [iteminfo][rigidity]
  weapon attack ratings and moves
      [iteminfo][weapon]
  techniques when wielded
      [iteminfo][techniques][weapon]
  armor coverage, warmth, and encumbrance
      [armor][coverage][iteminfo]
  armor rigidity
      [armor][coverage][iteminfo]
  armor fit and sizing
      [armor][fit][iteminfo]
  armor_stats
      [armor][protection]
  armor protection
      [armor][iteminfo][protection]
  book info
      [book][iteminfo]
  gun or other ranged weapon attributes
      [gun][iteminfo][weapon]
  gun armor piercing, dispersion and other stats
      [gun][iteminfo][misc]
  gunmod info
      [gunmod][iteminfo]
  ammunition
      [ammo][iteminfo]
  nutrients in food
      [food][iteminfo]
  food freshness and lifetime
      [food][iteminfo]
  basic food info
      [food][iteminfo]
  food character is allergic to
      [allergy][food][iteminfo]
  food with hidden poison or hallucinogen
      [food][hallu][iteminfo][poison]
  food that is made of human flesh
      [cannibal][food][iteminfo]
  item conductivity
      [conductivity][iteminfo]
  list of item qualities
      [iteminfo][quality]
  list of item actions
      [action][iteminfo]
  tool info
      [iteminfo][tool]
  bionic info
      [bionic][iteminfo]
  repairable and with what tools
      [iteminfo][repair]
  disassembly time and yield
      [disassembly][iteminfo]
  item description flags
      [flags][iteminfo]
  show available recipes with item as an ingredient
      [iteminfo][recipes]
  pocket info for a simple container
      [container][iteminfo][pocket]
  pocket info units - imperial or metric
      [iteminfo][pocket][units]
  pocket info for a multi-pocket item
      [iteminfo][multiple][pocket]
  ammo restriction info
      [ammo_restriction][iteminfo]
  vol_to_info
      [iteminfo][volume]
  weight_to_info
      [iteminfo][weight]
  final info
      [final][iteminfo]
  Armor values preserved after copy-from
      [armor][iteminfo][protection]
  item sizing display
      [display_name][item][iteminfo][sizing]
  display name includes item contents
      [contents][display_name][item]
  manhack
      [iuse_actor][manhack]
  tool transform when activated
      [iuse][tool][transform]
  cut_up_yields
  eyedrops
      [eyedrops][iuse]
  antifungal
      [antifungal][iuse]
  antiparasitic
      [antiparasitic][iuse]
  anticonvulsant
      [anticonvulsant][iuse]
  oxygen tank
      [iuse][oxygen_bottle]
  caffeine and atomic caffeine
      [atomic_caff][caff][iuse]
  towel
      [iuse][towel]
  thorazine
      [iuse][thorazine]
  prozac
      [iuse][prozac]
  inhaler
      [inhaler][iuse]
  panacea
      [iuse][panacea]
  xanax
      [iuse][xanax]
  avoid_serializing_default_values
      [json]
  spell_type handles all members
      [json]
  serialize_colony
      [json]
  serialize_map
      [json]
  serialize_pair
      [json]
  serialize_sequences
      [json]
  serialize_set
      [json]
  translation_text_style_check
      [json][translation]
  translation_text_style_check_error_recovery
      [json][translation]
  jsonin_get_string
      [json]
  item_colony_ser_deser
      [item][json]
  serialize_optional
      [json]
  3D_bresenham
      [line]
  test_normalized_angle
      [line]
  Test bounds for mapping x/y/z/ offsets to direction enum
      [line]
  direction_from
      [coords][line][point]
  direction_name
      [line]
  squares_closer_to_test
      [line]
  line_to_boundaries
      [line]
  line_to_regression
      [line]
  coord_point_line_to_consistency
      [coords][line][point]
  list basics
      [list]
  list insert and erase
      [list]
  list merge
      [list]
  list splice
      [list]
  list sort and reverse
      [list]
  list unique
      [list]
  list remove
      [list]
  list reserve
      [list]
  list resize
      [list]
  list assign
      [list]
  list insert
      [list]
  list emplace, move, copy, and reverse iterate
      [list]
  list reorder
      [list]
  list insertion styles
      [list]
  list perfect forwarding
      [list]
  line_attack
      [magic]
  remove_field_fd_fatigue
      [magic]
  spell name
      [magic][name][spell]
  spell level
      [level][magic][spell]
  experience to gain spell levels
      [level][magic][spell][xp]
  spell damage
      [damage][magic][spell]
  spell duration
      [duration][magic][spell]
  permanent spell duration depends on effect and level
      [magic][permanent][spell]
  spell range
      [magic][range][spell]
  spell area of effect
      [aoe][magic][spell]
  spell effect - target_attack
      [effect][magic][spell][target_attack]
  spell effect - summon
      [effect][magic][spell][summon]
  spell effect - recover_energy
      [effect][magic][recover_energy][spell]
  make_static_macro_test
      [make_static_macro]
  mx_minefield real spawn
      [!mayfail][map_extra][overmap]
  mx_minefield theoretical spawn
      [map_extra][overmap]
  Radius one 2D square centered at origin.
      [tripoint_range]
  Radius one 2D square centered at -4/-4/0.
      [tripoint_range]
  Radius one 2D square centered at -4/-4/0 in abs_omt coords.
      [tripoint_range]
  Radius three 3D square centered at 8/8/1.
      [tripoint_range]
  tripoint_range_iteration_order
      [tripoint_range]
  tripoint_range_handle_bad_predicates
      [tripoint_range]
  tripoint_range_circle_order
      [tripoint_range]
  tripoint_range_circle_sizes_correct
      [tripoint_range]
  tripoint_range_predicates_radius
      [tripoint_range]
  tripoint_range_predicates
      [tripoint_range]
  map_memory_keeps_region
      [map_memory]
  map_memory_defaults
      [map_memory]
  map_memory_remembers
      [map_memory]
  map_memory_overwrites
      [map_memory]
  map_memory_forgets
      [map_memory]
  shift_map_memory_seen_cache
  map_coordinate_conversion_functions
  destroy_grabbed_furniture
  map_bounds_checking
  tinymap_bounds_checking
  place_player_can_safely_move_multiple_submaps
  inactive_container_with_active_contents
      [active_item][map]
  milk_rotting
      [active_item][map]
  active_monster_drops
      [active_item][map]
  map_test_case_common
      [map_test_case]
  map_test_case_transform_consistency
      [map_test_case]
  map_test_case_transform_non_square
      [map_test_case]
  connects_to
      [connects][mapgen]
  mapgen_place_vehicles
  mapgen_remove_npcs
  mapgen_remove_vehicles
  martial arts
      [martial_arts]
  Martial art required weapon categories
      [martial_arts]
  Resistance vs. material portions
      [material]
  Portioned material flammability
      [material]
  Glass portion breakability
      [material][slow]
  math_parser_parsing
      [math_parser]
  math_parser_dialogue_integration
      [math_parser]
  mdarray_default_size_sensible
      [mdarray]
  monster::get_hit_base
      [hit][melee][monster]
  Character::get_hit_base
      [character][dex][hit][melee]
  monster::get_dodge_base
      [dodge][melee][monster]
  Character::get_dodge_base
      [character][dex][dodge][melee][skill]
  monster::get_dodge with effects
      [dodge][effect][melee][monster]
  player::get_dodge
      [dodge][melee][player]
  player::get_dodge with effects
      [dodge][effect][melee][player]
  player::get_dodge while grabbed
      [dodge][grab][melee][player]
  player::get_dodge stamina effects
      [dodge][melee][player][stamina]
  Charcter can dodge
  Incapacited character can't dodge
  Melee skill training caps
      [melee][melee_training_cap][skill]
  Damage type effectiveness vs. monster resistance
      [damage][melee]
  memorials
      [memorial]
  convert_legacy_memorial_log
      [memorial]
  memorial_log_dumping
      [memorial]
  mission_goal_condition_test
      [mission]
  food enjoyability
      [food][fun][modify_morale]
  dining with table and chair
      [chair][food][modify_morale][table]
  eating hot food
      [food][hot][modify_morale]
  drugs
      [drug][food][modify_morale]
  cannibalism
      [cannibal][food][modify_morale]
  sweet junk food
      [food][junk][modify_morale][sweet]
  junk food that is not ingested
      [junk][modify_morale][no_ingest]
  food allergies and intolerances
      [allergy][food][modify_morale]
  saprophage character
      [food][modify_morale][saprophage]
  ursine honey
      [food][honey][modify_morale][ursine]
  zapback_npc_unarmed
      [mondefense]
  zapback_npc_nonconductive_weapon
      [mondefense]
  zapback_npc_nonconductive_unarmed_weapon
      [mondefense]
  zapback_npc_reach_weapon
      [mondefense]
  zapback_npc_ranged_weapon
      [mondefense]
  zapback_npc_thrown_weapon
      [mondefense]
  zapback_npc_firing_ranged_reach_weapon
      [mondefense]
  zapback_npc_meleeattack_ranged_reach_weapon
      [mondefense]
  zapback_npc_electricity_immune
      [mondefense]
  zapback_monster
      [mondefense]
  monfactions_reciprocate
      [monfactions][monster]
  monfactions_attitude
      [monfactions][monster]
  monfaction_extend
      [monfactions][monster]
  Event-based monster spawns do not spawn outside event
      [mongroup][monster]
  Event-based monsters from an event-only mongroup
      [mongroup][monster]
  Using mon_null as mongroup default monster
      [mongroup]
  Nested monster groups spawn chance
      [mongroup]
  Nested monster group pack size
      [mongroup]
  mongroup_sets_quantity_correctly
      [mongroup]
  mongroup_multi_spawn_upgrades
      [mongroup]
  mongroup_multi_spawn_restrictions
      [mongroup]
  monster_attack
      [reachability][vision]
  monster_special_attack
      [reachability][vision]
  monster_throwing_sanity_test
      [balance][throwing]
  Mattack dialog condition test
      [mattack]
  monster_speed_square
      [speed]
  monster_speed_trig
      [speed]
  monster_extend_flags
      [monster]
  monster_broken_verify
      [monster]
  limit_mod_size_bonus
      [monster]
  monsters shouldn't see through floors
      [vision]
  moon phase repeats once per synodic month
      [calendar][moon][phase][synodic]
  lunar month is scaled by season default ratio
      [calendar][month][moon][season]
  moon phases each day for a month
      [calendar][moon][phase]
  moon phase changes at noon
      [calendar][change][moon][phase]
  moonlight at dawn and dusk
      [calendar][dawn][dusk][moon][moonlight]
  moonlight for each phase
      [calendar][moon][moonlight][phase]
  player_morale_empty
      [player_morale]
  player_morale_decay
      [player_morale]
  player_morale_persistent
      [player_morale]
  player_morale_optimist
      [player_morale]
  player_morale_bad_temper
      [player_morale]
  player_morale_killed_innocent
      [player_morale]
  player_morale_fancy_clothes
      [player_morale]
  player_morale_masochist
      [player_morale]
  player_morale_cenobite
      [player_morale]
  player_morale_plant
      [player_morale]
  player_morale_tough_temperature
      [player_morale]
  player_morale_stacking
      [player_morale]
  being knocked down triples movement cost
      [downed][move_cost]
  footwear may affect movement cost
      [move_cost][shoes]
  mutations may affect movement cost
      [move_cost][mutation]
  Crawl score effects on movement cost
      [move_cost]
  mutation category strength based on current mutations
      [category][mutations]
  Having all mutations give correct highest category
      [mutations][strongest]
  Having all pre-threshold mutations gives a sensible threshold breach power
      [breach][mutations]
  Mutation/starting trait interactions
      [mutations]
  Scout and Topographagnosia traits affect overmap sight range
      [mutations][overmap]
  The various type of triggers work
      [mutations]
  All valid mutations can be purified
      [mutations][purifier]
  Chance of bad mutations vs instability
      [instability][mutations]
  The mutation flags are associated to the corresponding base mutations
      [flags][mutations]
  name_generation
      [name]
  starting_items
      [slow]
  Generated character with category mutations
      [mutation]
  NPC faces zombies
      [npc_attack]
  npc_blacklist
      [npc][trade]
  npc_shop_cons_rates
      [npc][trade]
  npc_shopkeeper_item_groups
      [npc][trade]
  npc_talk_start
      [npc_talk]
  npc_talk_failures
      [npc_talk]
  npc_talk_failures_topic
      [npc_talk]
  npc_talk_describe_mission
      [npc_talk]
  npc_talk_stats
      [npc_talk]
  npc_talk_skills
      [npc_talk]
  npc_talk_wearing_and_trait
      [npc_talk]
  npc_talk_effect
      [npc_talk]
  npc_talk_service
      [npc_talk]
  npc_talk_location
      [npc_talk]
  npc_talk_role
      [npc_talk]
  npc_talk_class
      [npc_talk]
  npc_talk_allies
      [npc_talk]
  npc_talk_rules
      [npc_talk]
  npc_talk_needs
      [npc_talk]
  npc_talk_mission_goal
      [npc_talk]
  npc_talk_season
      [npc_talk]
  npc_talk_time
      [npc_talk]
  npc_talk_switch
      [npc_talk]
  npc_talk_or
      [npc_talk]
  npc_talk_and
      [npc_talk]
  npc_talk_nested
      [npc_talk]
  npc_talk_conditionals
      [npc_talk]
  npc_talk_items
      [npc_talk]
  npc_talk_combat_commands
      [npc_talk]
  npc_talk_vars
      [npc_talk]
  npc_talk_adjust_vars
      [npc_talk]
  npc_talk_vars_time
      [npc_talk]
  npc_talk_bionics
      [npc_talk]
  npc_faction_trust
      [npc_talk]
  test_talk_meta
      [npc_talk]
  npc_talk_effects
      [npc_talk]
  npc_change_topic
      [npc_talk]
  npc_compare_int_op
      [npc_talk]
  npc_test_tags
      [npc_talk]
  npc_compare_int
      [npc_talk]
  npc_arithmetic_op
      [npc_talk]
  npc_arithmetic
      [npc_talk]
  snippet-tag-test
  npc-movement
  npc_can_target_player
  optional_assignment_works
      [optional]
  optional_swap
      [optional]
  option_slider_test
      [option]
  set_and_get_overmap_scents
      [overmap]
  default_overmap_generation_always_succeeds
      [overmap][slow]
  default_overmap_generation_has_non_mandatory_specials_at_origin
      [overmap][slow]
  is_ot_match
      [overmap][terrain]
  mutable_overmap_placement
      [overmap][slow]
  overmap_terrain_coverage
      [overmap][slow]
  safecracking
      [activity][safecracking]
  shearing
      [activity][animals][shearing]
  boltcut
      [activity][boltcut]
  hacksaw
      [activity][hacksaw]
  oxytorch
      [activity][oxytorch]
  prying
      [activity][prying]
  activity interruption by distractions
      [activity][interruption]
  rectangle_containment_raw
      [point]
  rectangle_overlapping_inclusive
      [point]
  rectangle_overlapping_half_open
      [point]
  rectangle_containment_coord
      [point]
  cuboid_shrinks
      [point]
  point_to_from_string
      [point]
  tripoint_xy
      [point]
  closest_points_first_tripoint
      [point]
  closest_points_first_point_abs_omt
      [point]
  projectiles_through_obstacles
      [projectile]
  unskilled_shooter_accuracy
      [balance][ranged][slow]
  competent_shooter_accuracy
      [balance][ranged]
  expert_shooter_accuracy
      [balance][ranged]
  shot_features
      [gun][slow]
  shot_features_with_choke
      [gun][slow]
  shot_custom_damage_type
      [gun][slow]
  targeting_graph_linear_distribution
      [random][targeting_graph]
  targeting_graph_simple_limb_distribution
      [random][targeting_graph]
  targeting_graph_complex_linear_distribution
      [random][targeting_graph]
  targeting_graph_complex_limb_distribution
      [random][targeting_graph]
  targeting_graph_complex_target
      [random][targeting_graph]
  Default_anatomy_body_part_hit_chances
      [anatomy][random][targeting_graph]
  reachability_horizontal
      [cache][los][map][reachability][vision]
  reachability_vertical
      [cache][los][map][reachability][vision]
  clearing identified books
      [book][clear][identify][reading]
  identifying unread books
      [book][identify][reading]
  reading a book for fun
      [book][fun][reading]
  character reading speed
      [character][reading][speed]
  estimated reading time for a book
      [book][reading][time]
  reasons for not being able to read
      [reading][reasons]
  determining book mastery
      [book][mastery][reading]
  reading a book for skill
      [book][reading][skill]
  reading a book with an ebook reader
      [book][ereader][reading]
  blueprint_autocalc_only
      [blueprint][recipe]
  blueprint_autocalc_with_components
      [blueprint][recipe]
  reload_magazine
      [item][item_location][magazine][reload][visitable]
  reload_revolver
      [item][item_location][reload][visitable]
  revolver_reload_option
      [gun][reload][reload_option]
  magazine_reload_option
      [gun][reload][reload_option]
  belt_reload_option
      [gun][reload][reload_option]
  canteen_reload_option
      [liquid][reload][reload_option]
  reload_from_inventory_times
      [balance][inventory][reload]
  reload_magazines
      [reload]
  reload_gun_with_casings
      [gun][reload]
  reload_gun_with_magazine
      [gun][reload]
  liquid_reloading
      [reload]
  speedloader_reloading
      [gun][reload]
  gunmod reloading
      [gun][reload]
  reload_gun_with_integral_magazine
      [gun][reload]
  reload_gun_with_integral_magazine_using_speedloader
      [gun][reload]
  reload_gun_with_swappable_magazine
      [gun][reload]
  automatic_reloading_action
      [gun][reload]
  reload_liquid_container
      [liquid][reload]
  simple_requirements_dont_multiply
      [requirement]
  survivor_telescope_inspired_example
      [requirement]
  survivor_telescope_inspired_example_2
      [requirement]
  woods_soup_inspired_example
      [requirement]
  triple_overlap_1
      [requirement]
  triple_overlap_2
      [requirement]
  triple_overlap_3
      [requirement]
  deduplicate_repeated_requirements
      [requirement]
  requirement_extension
      [requirement]
  roll_remainder_distribution
      [rng]
  x_in_y_distribution
      [rng]
  random_entry_preserves_constness
      [rng]
  Rate of rotting
      [rot]
  Items rot away
      [rot]
  Hourly rotpoints
      [rot]
  safe_reference_returns_correct_object
      [safe_reference]
  safe_reference_invalidated_by_destructor
      [safe_reference]
  safe_reference_invalidated_by_assignment
      [safe_reference]
  safe_reference_not_shared_by_copy
      [safe_reference]
  shadowcasting_slope_inversion_regression_test
      [shadowcasting]
  shadowcasting_pillar_behavior_cardinally_adjacent
      [shadowcasting]
  shadowcasting_pillar_behavior_2_1_diagonal_gap
      [shadowcasting]
  shadowcasting_vision_along_a_wall
      [shadowcasting]
  shadowcasting_edgewise_wall_view
      [shadowcasting]
  shadowcasting_opaque_floors
      [shadowcasting]
  shadowcasting_transparent_floors
      [shadowcasting]
  shadowcasting_floating_wall
      [shadowcasting]
  shadowcasting_float_quad_equivalence
      [shadowcasting]
  greedy_simple_line_path
      [pathfinding]
  greedy_u_bend
      [pathfinding]
  find_overmap_path_u_bend
      [pathfinding]
  find_overmap_path_bridge
      [pathfinding]
  monster_speed_description
      [monster][speed_description]
  Test start dates
  Random dates
  Random scenario dates
  stats_tracker_count_events
      [stats]
  stats_tracker_total_events
      [stats]
  stats_tracker_minimum_events
      [stats]
  stats_tracker_maximum_events
      [stats]
  stats_tracker_event_time_bounds
      [stats]
  stats_tracker_with_event_statistics
      [stats]
  stats_tracker_watchers
      [stats]
  achievements_tracker
      [stats]
  stats_tracker_in_game
      [stats]
  achievements_tracker_in_game
      [stats]
  legacy_stats_tracker_save_loading
      [stats]
  starve_test
      [slow][starve]
  vitamin_process
      [vitamins]
  vitamin_equilibrium
      [vitamins]
  vitamin_multivitamin
      [vitamins]
  vitamin_daily
      [vitamins]
  starve_test_hunger3
      [slow][starve]
  all_nutrition_starve_test
      [slow][starve]
  tape_worm_halves_nutrients
  hunger
  string_formatter
  string_formatter_errors
  static_string_ids_equality_test
      [string_id]
  string_ids_intern_test
      [string_id]
  string_ids_collection_equality
      [string_id]
  string_id_sorting_test
      [string_id]
  string_test
  trim_by_length
      [string_trimming]
  str_cat
  str_append
  submap_empty_load
      [load][submap]
  submap_terrain_rle_load
      [load][submap]
  submap_terrain_load_invalid_ter_ids_as_t_dirt
      [load][submap]
  submap_furniture_load
      [load][submap]
  submap_trap_load
      [load][submap]
  submap_rad_load
      [load][submap]
  submap_item_load
      [load][submap]
  submap_field_load
      [load][submap]
  submap_graffiti_load
      [load][submap]
  submap_cosmetics_load
      [load][submap]
  submap_spawns_load
      [load][submap]
  submap_vehicle_load
      [load][submap]
  submap_construction_load
      [load][submap]
  submap_computer_load
      [load][submap]
  submap rotation
      [submap]
  submap rotation2
      [submap]
  daily solar cycle
      [dawn][day][dusk][night][sun]
  sunlight and moonlight
      [moonlight][sun][sunlight]
  noon sunlight levels
      [daylight][equinox][solstice][sun]
  sunrise and sunset
      [equinox][solstice][sun][sunrise][sunset]
  sun_highest_at_noon
      [sun]
  noon_sun_doesn't_move_much
      [sun]
  dawn_dusk_fixed_during_eternal_season
      [sun]
  sun_altitude_fixed_during_eternal_night_or_day
      [sun]
  sunrise_sunset_consistency
      [sun]
  movement_of_sun_through_day
      [sun]
  movement_of_noon_through_year
      [sun]
  noon_rises_towards_summer_solsitice_and_falls_towards_winter
      [sun]
  temp_crafting_inv_test_amount
      [crafting][inventory]
  temp_crafting_inv_test_quality
      [crafting][inventory]
  Item spawns with right thermal attributes
      [temperature]
  Rate of temperature change
      [temperature]
  Temperature controlled location
      [temperature]
  random_snippet_with_small_seed
      [rng][text_snippets]
  throwing distance test
      [balance][throwing]
  basic_throwing_sanity_tests
      [balance][throwing]
  throwing_skill_impact_test
      [balance][throwing]
  player_kills_zombie_before_reach
      [balance][scenario][throwing]
  time_to_throw_independent_of_number_of_projectiles
      [balance][throwing]
  get_quality
      [quality][tool]
  battery-powered tool qualities
      [battery][quality][tool]
  TranslationDocument loads valid MO
      [translations]
  TranslationDocument rejects invalid MO
      [translations]
  TranslationDocument loads all core MO
      [translations]
  No string buffer overlap in TranslationDocument
      [translations]
  TranslationManager translates message
      [translations]
  TranslationManager returns untranslated message as is
      [translations]
  TranslationManager returns empty string as is
      [translations]
  TranslationManager translates message with context
      [translations]
  TranslationPluralRulesEvaluator
      [translations]
  TranslationManager translates plural messages
      [translations]
  translations_sanity_test
      [translations]
  translations_macro_string_stability
      [translations]
  translations_macro_char_address
      [translations]
  try_parse_int_simple_parsing - int
      [try_parse_integer]
  try_parse_int_simple_parsing - long
      [try_parse_integer]
  try_parse_int_simple_parsing - long long
      [try_parse_integer]
  try_parse_int_locale_parsing - int
      [try_parse_integer]
  try_parse_int_locale_parsing - long
      [try_parse_integer]
  try_parse_int_locale_parsing - long long
      [try_parse_integer]
  uncraft difficulty and character skill
      [difficulty][skill][uncraft]
  uncraft from a damaged item
      [damage][uncraft]
  units_have_correct_ratios
      [units]
  energy parsing from JSON
      [units]
  power parsing from JSON
      [units]
  time_duration parsing from JSON
      [units]
  convert_length
      [convert][length][units]
  convert_volume
      [convert][units][volume]
  convert_weight
      [convert][units][weight]
  convert_velocity
      [convert][units][velocity]
  angle parsing from JSON
      [units]
  angles_to_trig_functions
  rounding
  Temperatures
      [temperature]
  Temperature delta
      [temperature]
  Specific energy
      [temperature]
  unload_revolver_naked_one_bullet
      [nonmagzine][unload]
  unload_revolver_naked_fully_loaded
      [nonmagzine][unload]
  unseal_and_spill
  value_ptr copy constructor
      [value_ptr]
  value_ptr copy assignment
      [value_ptr]
  value_ptr move constructor
      [value_ptr]
  value_ptr move assignment
      [value_ptr]
  vehicle_drag
      [engine][vehicle]
  vehicle_efficiency
      [engine][vehicle]
  ensure_fake_parts_enable_on_place
      [vehicle][vehicle_fake]
  ensure_fake_parts_enable_on_turn
      [vehicle][vehicle_fake]
  ensure_vehicle_weight_is_constant
      [vehicle][vehicle_fake]
  vehicle_collision_applies_damage_to_fake_parent
      [vehicle][vehicle_fake]
  vehicle_to_vehicle_collision
      [vehicle][vehicle_fake]
  ensure_vehicle_with_no_obstacles_has_no_fake_parts
      [vehicle][vehicle_fake]
  fake_parts_are_opaque
      [vehicle][vehicle_fake]
  open_and_close_fake_doors
      [vehicle][vehicle_fake]
  repair_vehicle_part
      [vehicle]
  verify_copy_from_gets_damage_reduction
      [vehicle]
  vehicle_parts_seats_and_beds_have_beltable_flags
      [vehicle][vehicle_parts]
  vehicle_parts_boardable_openable_parts_have_door_flag
      [vehicle][vehicle_parts]
  vehicle_parts_have_at_least_one_category
      [vehicle][vehicle_parts]
  faucet_offers_cold_water
      [vehicle][vehicle_parts]
  craft_available_via_vehicle_rig
      [vehicle][vehicle_craft]
  verify_vehicle_tank_refill
      [vehicle]
  check_capacity_fueltype_handling
      [vehicle]
  vehicle power with reactor
      [power][vehicle]
  power loss to cables
      [power][vehicle]
  Solar power
      [power][vehicle]
  Daily solar power
      [power][vehicle]
  maximum reverse velocity
      [power][reverse][vehicle]
  vehicle_ramp_test_59
      [ramp][vehicle]
  vehicle_ramp_test_60
      [ramp][vehicle]
  vehicle_ramp_test_61
      [ramp][vehicle]
  vehicle_level_test
      [ramp][vehicle]
  vehicle_split_section
      [vehicle]
  conjoined_vehicles
      [vehicle]
  crater_crash
      [vehicle]
  split_vehicle_during_mapgen
      [vehicle]
  detaching_vehicle_unboards_passengers
      [vehicle]
  destroy_grabbed_vehicle_section
      [vehicle]
  add_item_to_broken_vehicle_part
      [vehicle]
  starting_bicycle_damaged_pedal
      [vehicle]
  Unfolding vehicle parts and testing degradation
      [degradation][item][vehicle]
  Check folded item damage transfers to parts and vice versa
      [item][vehicle]
  power_cable_stretch_disconnect
  Racking and unracking tests
      [bikerack][vehicle]
  vehicle_turret
      [gun][magazine][vehicle]
  vision_daylight
      [shadowcasting][vision]
  vision_day_indoors
      [shadowcasting][vision]
  vision_light_shining_in
      [shadowcasting][vision]
  vision_no_lights
      [shadowcasting][vision]
  vision_utility_light
      [shadowcasting][vision]
  vision_wall_obstructs_light
      [shadowcasting][vision]
  vision_wall_can_be_lit_by_player
      [shadowcasting][vision]
  vision_crouching_blocks_vision_but_not_light
      [shadowcasting][vision]
  vision_see_wall_in_moonlight
      [shadowcasting][vision]
  vision_player_opaque_neighbors_still_visible_night
      [shadowcasting][vision]
  vision_single_tile_skylight
      [shadowcasting][vision]
  vision_junction_reciprocity
      [reciprocity][vision]
  vision_blindfold_reciprocity
      [reciprocity][vision]
  vision_moncam_basic
      [moncam][shadowcasting][vision]
  vision_moncam_otherz
      [moncam][shadowcasting][vision]
  vision_vehicle_mirrors
      [shadowcasting][vehicle][vision]
  vision_vehicle_camera
      [shadowcasting][vehicle][vision]
  vision_vehicle_camera_skew
      [shadowcasting][vehicle][vehicle_fake][vision]
  vision_moncam_invalidation
      [moncam][shadowcasting][vision]
  vision_bright_source
      [vision]
  vision_inside_meth_lab
      [moncam][shadowcasting][vision]
  visitable_remove
      [visitable]
  inventory_remove_invalidates_binning_cache
      [inventory][visitable]
  visitable_summation
  avatar diving
      [diving]
  weakpoint_basic
      [monster][weakpoint]
  weakpoint_practice
      [monster][weakpoint]
  Check order of weakpoint set application
      [monster][weakpoint]
  Check damage from weakpoint sets
      [monster][weakpoint]
  Check deferred weakpoint set loading
      [monster][weakpoint]
  Check copy-from inheritance between sets and inline weakpoints
      [monster][weakpoint]
  weary_assorted_tasks
      [activities][weary]
  weary_recovery_mutations
      [activities][mutations][weary]
  weary_recovery
      [activities][weary]
  weary_24h_tasks
      [activities][weary]
  weather realism
      [weather]
  eternal_season
      [weather]
  local wind chill calculation
      [weather][wind_chill]
  widget value strings
      [string][value][widget]
  text widgets
      [text][widget]
  number widgets with color
      [color][number][widget]
  graph widgets
      [graph][widget]
  graph widgets with color
      [color][graph][widget]
  widgets showing avatar stats with color for normal value
      [color][stats][widget]
  widget showing character fatigue status
      [widget]
  widgets showing avatar health with color for normal value
      [color][health][widget]
  widgets showing body temperature and delta
      [widget]
  widgets showing avatar stamina
      [avatar][stamina][widget]
  widgets showing avatar weight
      [weight][widget]
  widgets showing avatar attributes
      [avatar][widget]
  widgets showing activity level
      [activity][widget]
  widgets showing move counter and mode
      [move_mode][widget]
  thirst and hunger widgets
      [widget]
  widgets showing movement cost
      [move_cost][widget]
  widgets showing Sun and Moon position
      [widget]
  widget showing body part status text
      [bp_status][widget]
  compact bodypart status widgets + legend
      [bp_status][widget]
  outer armor widget
      [armor][widget]
  radiation badge widget
      [radiation][widget]
  moon and lighting widgets
      [widget]
  compass widget
      [compass][widget]
  layout widgets in columns
      [columns][layout][widget]
  widgets showing weather conditions
      [weather][widget]
  multi-line overmap text widget
      [overmap][widget]
  Custom widget height and multiline formatting
      [widget]
  Dynamic height for multiline widgets
      [widget]
  Widget alignment
      [widget]
  Clause conditions - pure JSON widgets
      [clause][condition][widget]
  widget disabled when empty
      [widget]
  widget rows in columns
      [widget]
  W_NO_PADDING widget flag
      [widget]
  Wield time test
      [wield]
  zones_custom
      [zones]
1014 test cases
```
</details>

# Avoid trashing NTFS through plan9

`mkdir -p /usr/local/build/linux-tiles-sounds-x64`

`mount --bind /usr/local/build/linux-tiles-sounds-x64 out/build/linux-tiles-sounds-x64`

# WLSg

`sudo service dbus start`

`eval $(dbus-launch --sh-syntax)`

`options.json` : `ENABLE_JOYSTICK` = `false`

## Debug from vscode into WSL: Ubuntu-22.04 via gdbserver
```
...
"MIMode": "gdb",
"request": "launch",
"miDebuggerServerAddress": "localhost:port",
"useExtendedRemote": true,
...
```