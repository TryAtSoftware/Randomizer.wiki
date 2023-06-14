# Migrating from v1.x.x to v2.x.x

This major release aimed to make the process or registering randomization rules much more simpler and understandable.
In order to achieve this, we had to replace the old `AddRandomizationRule` and `OverrideRandomizationRule` methods with a single `Randomize` method (that offers the same set of overloads).