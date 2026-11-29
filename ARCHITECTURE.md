# Architecture and Design Decisions

## 1. Inheritance in the Domain Model

The main base class in my project is the abstract class `Animal`.

The animal hierarchy is:

```text
Animal
├── Monkey
├── Lion
├── Penguin
├── HoneyBadger
├── Kangaroo
├── Dolphin
└── Frog
```

`Animal` contains common properties and behavior:

- `Id`
- `Name`
- `Description`
- `Satiety`
- `CrazyAction()`
- `ReactToNeighbor(...)`

Each concrete animal class inherits from `Animal` and implements its own behavior.

For example, `Monkey` inherits from `Animal`:

```csharp
public class Monkey : Animal, IJumpable, IVocalizable
{
    public override string TypeName => "Monkey";

    public override string CrazyAction()
    {
        if (Satiety <= 0)
        {
            return "The monkey has no energy.";
        }

        Satiety -= 15;
        return $"The monkey acts strangely. Satiety: {Satiety}";
    }
}
```

The `Monkey` class uses the common properties from `Animal`, but it also has monkey-specific behavior. It implements `IJumpable` and `IVocalizable`, so a monkey can jump and make a sound.

This inheritance is useful because the repositories can work with the base type `Animal`, while the program still keeps the real concrete type of every animal.

The project also uses inheritance in the database model. All database records are stored in the `Characters` table. Entity Framework uses the `AnimalType` discriminator column to identify the real type.

For example:

```csharp
builder.HasDiscriminator<string>("AnimalType")
    .HasValue<MonkeyRecord>("Monkey")
    .HasValue<LionRecord>("Lion")
    .HasValue<PenguinRecord>("Penguin")
    .HasValue<HoneyBadgerRecord>("HoneyBadger")
    .HasValue<KangarooRecord>("Kangaroo")
    .HasValue<DolphinRecord>("Dolphin")
    .HasValue<FrogRecord>("Frog");
```

This is called TPH, or Table-per-Hierarchy. It means that all animal records are stored in one table, and the discriminator tells EF Core which concrete type each row represents.

## 2. Saving the World and Group Membership

The world is saved as a `WorldDto`.

The DTO contains two main lists:

```csharp
public sealed class WorldDto
{
    public int Version { get; set; }
    public List<EnclosureDto> Enclosures { get; set; } = new();
    public List<CharacterDto> Characters { get; set; } = new();
}
```

`EnclosureDto` stores the group information:

- enclosure ID
- enclosure name
- allowed animal type

`CharacterDto` stores the animal information:

- animal ID
- animal type
- name
- description
- satiety
- enclosure ID

For example, a saved animal contains:

```csharp
public sealed class CharacterDto
{
    public string Id { get; set; } = string.Empty;
    public string Type { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public int Satiety { get; set; }
    public string EnclosureId { get; set; } = string.Empty;
}
```

The `EnclosureId` connects an animal with its group. Therefore, the world state and group membership are saved together.

The EF Core database has two tables:

```text
Enclosures
    1
    |
    | one-to-many
    |
Characters
```

One enclosure can contain many characters. Every character has an `EnclosureId` foreign key.

The database relationship is configured as follows:

```csharp
builder.HasMany(e => e.Characters)
    .WithOne(c => c.Enclosure)
    .HasForeignKey(c => c.EnclosureId)
    .OnDelete(DeleteBehavior.Cascade);
```

When the world is saved through `EfWorldStorage`, the old characters and enclosures are deleted and the new complete snapshot is inserted inside one transaction.

```csharp
await using var transaction =
    await db.Database.BeginTransactionAsync(token);

await db.Characters.ExecuteDeleteAsync(token);
await db.Enclosures.ExecuteDeleteAsync(token);

await db.Enclosures.AddRangeAsync(enclosures, token);
await db.Characters.AddRangeAsync(characters, token);

await db.SaveChangesAsync(token);
await transaction.CommitAsync(token);
```

If an error happens, the transaction is rolled back. This prevents saving only half of the world.

## 3. Migrations and LocalDB Setup

The project uses Entity Framework Core with SQL Server LocalDB.

The default EF Core connection string is:

```text
Server=(localdb)\MSSQLLocalDB;Database=CrazyUniverseEfDb;Trusted_Connection=True;TrustServerCertificate=True;
```

The application configuration is stored in `appsettings.json`:

```json
{
  "Storage": {
    "Provider": "EfCore",
    "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=CrazyUniverseDb;Trusted_Connection=True;TrustServerCertificate=True;",
    "EfConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=CrazyUniverseEfDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

The project already contains the `InitialCreate` migration.

This migration creates:

- the `Enclosures` table
- the `Characters` table
- the `AnimalType` discriminator column
- the foreign key from `Characters` to `Enclosures`

To prepare the database, LocalDB must be installed with Visual Studio. Then the database can be created with the EF Core command:

```bash
dotnet ef database update \
  --project CrazyUniverse.Core \
  --startup-project CrazyUniverse.WpfApp
```

If a new migration is needed after changing the EF model, it can be created with:

```bash
dotnet ef migrations add AddNewChange \
  --project CrazyUniverse.Core \
  --startup-project CrazyUniverse.WpfApp
```

The design-time factory in `DesignTimeDbContextFactory` provides the connection string for EF Core tools.

## 4. Restoring Correct Types and Relationships

Loading the database does not directly create WPF objects. First, the database records are converted into `WorldDto` objects by `EfWorldMapper`.

The mapper checks the discriminator and creates the correct record type:

```csharp
return normalizedType switch
{
    "Monkey" => new MonkeyRecord(),
    "Lion" => new LionRecord(),
    "Penguin" => new PenguinRecord(),
    "HoneyBadger" => new HoneyBadgerRecord(),
    "Kangaroo" => new KangarooRecord(),
    "Dolphin" => new DolphinRecord(),
    "Frog" => new FrogRecord(),
    _ => throw new InvalidWorldDataException(...)
};
```

After loading, `WorldMapper` validates the data and uses `AnimalCatalog` to create the correct domain object.

For example, if the saved type is `"Monkey"`, the result is a real `Monkey` object, not just an `Animal` object.

The validator checks:

- the world version
- duplicate IDs
- unknown animal types
- invalid names
- invalid descriptions
- satiety outside the range from 0 to 100
- invalid enclosure IDs
- an animal being placed in the wrong enclosure

The type-specific repositories are then restored through `ZooWorld`. This means that monkeys are placed in the monkey repository, lions in the lion repository, and so on.

Reaction behavior is not saved as separate database records. It is part of the domain model. After loading, the correct concrete animal types and typed repositories are restored, so the existing reaction behavior works again for animals in the same group.

## 5. SOLID Refactoring: Before and After

### Before

Originally, the ViewModel was more connected to storage details. It had to know which provider was being used and check provider names itself.

For example, it used logic similar to this:

```csharp
private bool IsDatabaseProvider()
{
    return _storageProvider == "LocalDb"
        || _storageProvider == "EfCore";
}
```

This means that adding a new database provider would require changing the ViewModel.

The ViewModel also had to know whether a file dialog was needed for a specific provider.

### After

In the current version, the application startup code in `App.xaml.cs` selects the storage implementation.

The ViewModel depends on the abstraction:

```csharp
private readonly IWorldStorage? _worldStorage;
```

The interface is:

```csharp
public interface IWorldStorage
{
    Task SaveAsync(
        WorldDto world,
        string path,
        CancellationToken token = default);

    Task<WorldDto> LoadAsync(
        string path,
        CancellationToken token = default);
}
```

There are several implementations:

- `JsonWorldStorage`
- `XmlWorldStorage`
- `SqlWorldStorage`
- `EfWorldStorage`

The application chooses the implementation in the composition root:

```csharp
services.AddSingleton<IWorldStorage>(
    _ => CreateStorage(provider, connectionString, efConnectionString));
```

The ViewModel receives the abstraction instead of creating a concrete storage class:

```csharp
services.AddTransient(sp => new MainViewModel(
    sp.GetRequiredService<ZooWorld>(),
    sp.GetRequiredService<IWorldStorage>(),
    sp.GetRequiredService<WorldMapper>(),
    sp.GetRequiredService<IFileDialogService>(),
    provider,
    isFileBasedStorage));
```

This is an example of the Dependency Inversion Principle because `MainViewModel` depends on `IWorldStorage`, not on `JsonWorldStorage` or `EfWorldStorage`.

It also improves the Open/Closed Principle. A new storage provider can be added without rewriting the save and load logic in `MainViewModel`.

## 6. One Domain Rule Protected by a Domain Method

One rule in the project is that satiety must be between 0 and 100.

The constants are defined in the domain model:

```csharp
public const int MinSatiety = 0;
public const int MaxSatiety = 100;
```

Animal actions change satiety only through domain behavior. For example, the monkey's `CrazyAction()` checks its energy and then decreases satiety:

```csharp
public override string CrazyAction()
{
    if (Satiety <= 0)
    {
        return "The monkey has no energy.";
    }

    Satiety -= 15;
    return "The monkey performed a crazy action.";
}
```

The save data is also checked by `WorldValidator`. If a loaded character has a satiety value outside the valid range, loading fails with `InvalidWorldDataException`.

This prevents invalid world data from entering the domain.

The rule is therefore protected in two places:

- domain actions protect normal runtime changes;
- `WorldValidator` protects restoration from saved data.

## 7. Entity, Value Concept, and Aggregate Boundary

### Entity

`Animal` is an entity because it has a stable identity.

Its identity is stored in the `Id` property:

```csharp
public string Id { get; }
```

Two animals with the same name are still different animals if they have different IDs.

### Value Concept

`Satiety` is currently represented by an integer between 0 and 100. In the current implementation, it is a value concept rather than a separate value-object class.

It has no separate identity. Only its value is important.

If the model is extended in the future, it could become a real value object such as:

```csharp
public sealed class Satiety
{
    public int Value { get; }

    public Satiety(int value)
    {
        if (value < 0 || value > 100)
        {
            throw new ArgumentOutOfRangeException(nameof(value));
        }

        Value = value;
    }
}
```

For the current project, the correct description is that `Satiety` is a bounded value concept implemented as an `int`.

### Aggregate Boundary

`ZooWorld` is the main world coordinator. It owns the animal repositories and controls operations such as adding, removing, restoring, and retrieving animals.

Each `Repository<T>` contains animals of one concrete type and controls neighbor reactions inside that group.

For example:

- `Repository<Monkey>` contains monkeys;
- `Repository<Lion>` contains lions;
- `Repository<Penguin>` contains penguins.

The repository is the local boundary for group reactions. A monkey reacts to other monkeys in the same repository, but not to an animal in a different repository.

`ZooWorld` is the larger consistency boundary for the complete world. This is especially important during restoration, because the whole world must be validated and restored together.

## Conclusion

The project uses inheritance both in the domain model and in the EF Core persistence model. The world is stored as a complete snapshot containing enclosures and characters. LocalDB and EF Core migrations create the database structure. During loading, the saved discriminator and type keys are used to recreate the correct concrete animal classes and restore their enclosure membership.

The main SOLID improvement is that the WPF ViewModel now depends on `IWorldStorage`, while the concrete storage provider is selected in `App.xaml.cs`. Domain rules such as the satiety range are protected by animal methods and validation during restoration.