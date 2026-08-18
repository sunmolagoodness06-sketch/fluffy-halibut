Add a `flatten` option to `override`, so a field contributes its keys directly to the dictionary of the class holding it instead of being nested under a key of its own.

A flattened field has to be an _attrs_ class, a dataclass, a TypedDict, or a mapping. For the classes, unstructuring merges that field's keys into the result, and structuring builds the field from those same keys in the payload.

Renames on the flattened class' own fields apply as usual, however its hook was configured. A flattened generic has its type arguments substituted through every level of flattening. Flattening is recursive, so a flattened class may flatten fields of its own; a field that is not itself flattened keeps its own key, even when its type flattens fields.

A flattened field with a default is only built when the payload carries one of its keys, and while it equals its default, `omit_if_default` drops all of its keys. Structuring failures inside it are reported through the holding class' error.

A flattened field may also be a union of those types, with `None` allowed. It contributes the keys of every member, and structuring builds the one member the payload carries, reading for it only that member's keys. With `None` among the members and none of the union's keys present, the field is left empty. Unstructuring contributes the keys of whichever member the value is; a field left empty contributes none.

Each member has to be recognizable from one key. Generating either hook fails with a `ValueError` unless every member contributes a key the payload always carries for it that no other member contributes at all. A key carried only sometimes cannot tell a member apart, whether because the field behind it has a default or because the member reaches it through a flattened field that has one.

A flattened mapping instead collects every payload key no other field claims. It is always built, receiving an empty mapping when nothing is left over. Its contents are only known at runtime, so it may hold a key belonging to another field. That entry is not a leftover: unstructuring emits from the mapping only keys no field claims, and whether a key is claimed never depends on whether its field was emitted.

With `forbid_extra_keys`, a key is unknown only when neither a field of the class nor any field reachable through flattening claims it. A class with a mapping-typed flattened field never reports unknown keys.

Flattening that is not well defined is refused whichever hook is generated. Generating either has to fail with a `ValueError` when a flattened field is also renamed, when its type is unsupported, when two fields would claim the same key, when two fields both collect the leftover keys, when a leftover-collecting class is itself flattened, when a class would be flattened into itself directly or around a longer chain, and when the flattened type carries a hook of its own rather than one derived from its fields.

The option has to work both as a keyword argument to the hook generators and through `typing.Annotated`, and for TypedDicts on both sides: one may hold a flattened field, structuring it under its own key and dropping the keys it consumed, and one may itself be flattened, contributing its own keys.

The tagged union strategy has to keep working. A member collecting the leftover keys must not receive the union's tag among them, whatever the tag is named and whether or not extra keys are forbidden.

Finally, unions of _attrs_ classes are disambiguated by the keys in the payload, so a class with a flattened field is recognized by the keys that field contributes rather than by the field's own name.
