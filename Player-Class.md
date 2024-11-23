
The Player class inherits from the Enemy class, taking over all of its methods and attributes. Gains three new attributes - experience, experience_per_level and murder_count. When passing *args into super().__init__(*args), experience_worth is set to 0.

Attributes:
* name: str
* max_hp: float
* hp: float
* defense: float
* attack: float
* crit_rate: float
* crit_damage: float
* level: int
* experience_worth: =0
* experience: float
* experience_per_level: float
* is_alive: bool
* constant_multiplier: float
* inventory: list
* murder_count: int

Methods:
* take_damage(self, damage): damages for set amount, no output
* heal(self, amount): heals for set amount, then outputs to console the amount of healing
* talk(self, words): prints self.name says: words
* action_attack(self, target, weapon): Calls weapon.attack_weapon(target, self) if weapon != None, else calls fist.attack_weapon(target, self)
* say_info(self): Lists its attributes, excluding is_alive, experience, experience_per_level, experience_worth and constant_multiplier
* calculate_constant_multiplier(self): returns 0.99 + self.level / 100, used for level scaling
* obtain_item(self, item): adds item.name.lower() to self.inventory
* drop_item(self, item): removes item.name.lower() from self.inventory
* list_inventory(self): loops through the inventory, printing each item's attributes
* prompt_attack(self): lists enemies and their attributes, then ask the player which one they want to attack. If no valid enemy entered, repeats until valid target. Then calls self.ask_weapon(choice)
* ask_weapon(self, target): calls self.list_inventory(), then asks the player to input which weapon they want to use. If valid, translate weapon using Weapon.instances to then call weapon.attack_weapon(target, self). If input is flee, calls self.prompt_attack()
* level_up(self): checks whether self.experience >= self.experience_per_level, and while that is true, subtracts self.experience_per_level from self.experience and then calls self.recalculate_stats_on_level_up()
* recalculate_stats_on_level_up(self): sets constant_multiplier to self.calculate_constant_multiplier(), then divides most of its attributes by it, increases level by 1, prints that the player has leveled up, recalculates constant multiplier, lastly multiplies most of its attributes by constant_multiplier
* print_end_stats(self): called when the player dies, prints the player's level, experience points and experience points until next level

