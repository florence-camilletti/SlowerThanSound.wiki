> # Entity Manager  
> Extends Node2D  

### Description
A manager class that holds and maintains all physical 'objects' on the map. Including other ships, torpedoes, etc.
### Variables
* manager_node
* rng
* timer
* entity_list
* enemy_chance
* num_enemies
* max_enemies
### Signals
* entity_created
* entity_destroyed
### Constructors
* \_ready
* \_process
* \_to_string
### Methods
* create_entity
* create_torpedo_launch
* on_entity_death
* \_make_new_enemy
* check_collisions

***
> # Ship Manager  
> Extends ShipSystemBase  

### Description
A manager class that coordinates between ship systems. Responsible for most of the internal data transfers.
### Variables
* abcd
### Constructors
* abcd
### Methods
* abcd
