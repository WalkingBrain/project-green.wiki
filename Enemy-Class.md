The Enemy class inherits from the Entity class, but expands on it quite a lot. Now requires name, hp, defense, attack, crit_rate, crit_damage, level, experience_worth. Keeps the dictionary and list from the Entity class. All attributes are now passed to super().__init__(*args) multiplied by constant_multiplier

Attributes:
* name: str
* max_hp: float
* hp: float
* defense: float
* attack: float
* crit_rate: float
* crit_damage: float
* level: int
* experience_worth: float
* is_alive: bool
* constant_multiplier: float

Methods:
* take_damage(self, damage): damages for set amount, no output
* heal(self, amount): heals for set amount, then outputs to console the amount of healing
* talk(self, words): prints self.name says: words
* action_attack(self, target, weapon): Calls weapon.attack_weapon(target, self) if weapon != None, else calls fist.attack_weapon(target, self)
* say_info(self): Lists its attributes, excluding is_alive and experience_worth
* calculate_constant_multiplier(self): returns 0.99 + self.level / 100, used for level scaling