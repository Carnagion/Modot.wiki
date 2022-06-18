**Modot** defines a mod as a collection of C# assemblies (`.dll` files), XML documents (`.xml` files), and resource packs (`.pck` files).  
These are all optional - meaning it is possible to have a mod with multiple assemblies, XML documents, and resource packs, but it is also possible to have a mod with none of each (though that would essentially do nothing).

# Mod metadata

When loading mods, **Modot** does not actually load it all in one go. Instead, it loads mod *metadata* first. The metadata of a mod contains information about its name, author, and so on, but most importantly, it contains information about dependencies, incompatibilities, and load order. This information is crucial to have, as it lets **Modot** perform validity checks and load mods in the correct order to prevent conflicts or other issues.

Specifically, a mod's metadata contains the following information:
- `Id`: This is the unique ID of a mod. No two mods can have the same ID.
- `Name`: This is the (non-unique) name of a mod. **Modot** does not actually use this for any purpose, but it exists for use by developers (eg. when displaying loaded mods, or creating mod managers).
- `Author`: This is the individual or group who created the mod. Similar to the mod's name, **Modot** has no use for it, and it exists solely for use by developers.
- `Dependencies`: These are the IDs of other mods that the mod depends on. A mod must always be loaded along with its dependencies, if any - usually after them, but not necessarily.
- `Incompatible`: These are the IDs of other mods that the mod is incompatible with. A mod must never be loaded along with its incompatibilities, if any.
- `After`: These are the IDs of other mods that must be loaded *before* the mod. They don't necessarily have to be present - but if they are, then the mod must be loaded after them.
- `Before`: These are the IDs of other mods that must be loaded *after* the mod. They don't necessarily have to be present - but if they are, then the mod must be loaded before them.

Any directory with a `Mod.xml` file is considered to be a mod directory. It follows from this that for **Modot** to successfully recognise and load a mod from a directory, it *must* contain a `Mod.xml` file directly inside it.

Here is a sample `Mod.xml` file:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Mod>
    <Id>Mod ID</Id>
    <Name>Mod name</Name>
    <Author>Mod author(s) name</Author>
    <Dependencies>
        <item>Dependency 1 ID</item>
        <item>Dependency 2 ID</item>
        <!-- etc -->
    </Dependencies>
    <Incompatible>
        <item>Incompatible 1 ID</item>
        <item>Incompatible 2 ID</item>
        <!-- etc -->
    </Incompatible>
    <After>
        <item>Load after 1 ID</item>
        <item>Load after 2 ID</item>
        <!-- etc -->
    </After>
    <Before>
        <item>Load before 1 ID</item>
        <item>Load before 2 ID</item>
        <!-- etc -->
    </Before>
</Mod>
```