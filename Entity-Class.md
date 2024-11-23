The entity class requires these arguments: name, hp and defense. The class keeps a list and a dictionary, instances and instance_names. Instances is a list that should be used when you need indexing, and instance_names is a dictionary primarily used for translating user input to an instance of the class.

Attributes:
* name: str
* max_hp: float
* hp: float
* defense: float
* is_alive: bool

Methods:
* take_damage(self, damage): damages for set amount, no output
* heal(self, amount): heals for set amount, then outputs to console the amount of healing
* talk(self, words): prints self.name says: words

