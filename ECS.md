The [application](https://github.com/ThePhysicsGuys/Physics3D/tree/master/application) makes use of an Entity Component System (ECS) to manage the objects within the scene. In an ECS, every object is represented as an entity. Every entity consists of zero or more components, which contains state or data. Components can be added, deleted and mutated at runtime. 

# Registry
The [registry](https://github.com/ThePhysicsGuys/Physics3D/blob/master/engine/ecs/registry.h) is our implementation of an ECS. In the registry, entities are represented as numbers according to the corresponding `registry traits`. Registry traits are identified with a unique template parameter and contain information on the type of number used to representent entities (e.g. `long` or `char`). The registry is desiged to be the one and only interface to interact with entities. Therefore only the registry can create and destroy entities, only the registry can add, remove and get components.

## Registry Traits
Registry traits contain three types:
* `representation_type`: This represents the type of an entity as it is being stored in the registry. The user should not work with this type. The `representation_type` should be double the size of the `entity_type`, because the first part will be used to store the parent of the entity, and the second part is used for the unique identifier of the entity.
* `entity_type`: This represents the type of an entity and is used for the unique identifier of every entity. The size of this type limits the amount of possible entities in the registry.
* `components_type`: Like entities, every component type has a unique identifier of this type. The size of this type limits the amount of possible component types in the registry.
Registry traits contain two fields:
* `entity_mask`: This field is used to mask out the parent or the entity from a `representation_type`. Its value is an `entity_type` with all bits set to one.
* `parent_shift`: This field is used to binary shift a `representation_type` until only the parent remains. Its value is always the amount of bits of the ´entity_type´.

## Registry types
Right now there are three types of registries defined, of which only `Registry64` is used in the applications.
* `typedef Registry<std::uint16_t> Registry16`
* `typedef Registry<std::uint32_t> Registry32`
* `typedef Registry<std::uint64_t> Registry64`

## Creating a registry
Registries can be created as follows:
```c++
// Creates an empty registry with registry_traits<std::uint64_t>
Registry<std::uint64_t> registry;

// Or you can use the predefined alias
Registry64 registry;
```

## Creating and destroying entities
The registry is used to create and destroy entities:
```c++
// Creates an entity with zero components and no parent. Returns the identifier of the created entity.
auto id = registry.create();

// Destroys the entity and releases its identifier to be reused in the future.
registry.destroy(entity);
```

You can also supply a parent entity when creating a new entity:
```c++
auto parent = registry.create();
auto child = registry.create(parent);
```

## Components
Components are used to add state or behaviour to entities. Every component has a unique identifier of type `components_type` within the registry. Every component needs to extend the [`RefCountable`]("") struct. This is because instead of storing a raw component pointer, the registry stores an [`intrusive_ptr`](""). This behaves the same as a `shared_ptr` but avoids the necessity of storing (and copying or moving) the reference count in the `shared_ptr` object. The `intrusive_ptr` is also alias `Ref` for simplicity.

## Creating and removing components
Components are added using functions similar to `emplace_back` of `std::vector`. Removal of components only happens if the reference count reaches zero.
```c++
struct Name : RefCountable {
  std::string name;
  Name(const std::string& name) : name(name) {}
}

// Creates a new component of type `Name` using the supplied parameters and adds it to the entity
Ref<Name> component = registry.add<Name>(entity, "Leonardo da Vinci");

// Removes the component of type `Name` from the given entity, returns whether the erasure was successful
bool removed = registry.remove<Name>(entity);
```

## Getting components
There are multiple ways to get components, this are ways to get a single component:
```c++
// Gets a `Ref` of the `Name` component of the entity.
Ref<Name> name = registry.get<Name>(entity);

// Gets a `Ref` of the `Name` component of the entity. If no such component is found, a new one is created and returned.
Ref<Name> name = registy.getOrAdd<Name>(entity, "Vincent van Gogh");

// Gets a **copy** of the `Name` component of the entity. If no such component is found, the default value is returned instead.
Name name = registry.getOr<Name>(entity, "Che Guevara");
```

## Utility functions
```c++
// Returns whether the given entity exists in the registry.
bool exists = registry.contains(entity);

// Returns whether the given entity has a `Name` component.
bool hasName = registry.has<Name>(entity);
```