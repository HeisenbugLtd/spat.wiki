# Basics

All data types denoting an entity extracted from the JSON files are derived from a single `abstract tagged type` in `SPAT.Entity`.

## Inheritance Tree
```
SPAT.Entity.T (abstract) - Denotes some kind of entity
|
+- SPAT.Entity_Line.T - Denotes an entity from a file with line information
|  |
|  +- SPAT.Entity_Location.T - Denotes an entity from a file with line and column information
|     |
|     +- SPAT.Flow_Item.T - A flow information entity.
|     |
|     +- SPAT.Proof_Item.T - A proof item (aka. VC, or Verification Condition)
|`
+ SPAT.Proof_Attempt.T - A proof attempt.
|
+ SPAT.Timing_Item - A timing object (global timings for a file)
```
**TODO** `SPAT.Entity_Line.T` and `SPAT.Entity_Location.T` should be `abstract`, we never instantiate objects of this type.

These types map more or less directly to the JSON objects in the `.spark` files.

## Putting it together

Parsed data is stored on a per entity basis in the `SPARK_Info.T` type in a hash map indexed by the entity name (see `SPARK_Info.Analyzed_Entities). For the reason that the `Timing_Item` is associated with a single file, not an entity, these are stored outside of the entities structure in a hash map indexed by filenames.

### Structure of an `Analyzed_Entity`

First of all, the stupid thing: Each entity stores the name of the file where it comes from. For now, the only time this field is needed is when trying to collect the timing data from a `SPARK 2020` file (the `2019` version had a global timings field, so there this wasn't needed).
**TODO** Optimize this to provide cross-reference information between entities and files.

Each instance of an `Analyzed_Entity` contains a single tree (`Multiway_Tree`) which stores all entities. The nodes where certain entities start are marked with what I call Sentinel elements which collect information about their children and a `Cursor` to each of these nodes is stored.

This can be imagined roughly like that.

```
Analyzed_Entity.The_Tree
|
+- Flows_Sentinel
|  |
|  +-Flow_Item.T
|  |
|  +- Flow_Item.T
|  |
|  + ...
|
+- Proofs_Sentinel
   |
   +- Proof_Item.T
   |
   +- Proof_Item.T
   |
   + ...
```

