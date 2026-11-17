

# Entity framewrok

## Installation

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 10.0.0
dotnet tool install --global dotnet-ef --version 10.0.1
```

## Usage


```bash
dotnet ef migrations add [migration-name] --output-dir Migrations
```

You can remove migrations by

```bash
dotnet ef migrations remove 
```

If you have problem with dotnet ef ou have to add it to global path:

```bash
export PATH="$PATH:$HOME/.dotnet/tools
```

## Anotations and implicit flows

Unfortunatelly (for me) entity framework works primarly with names of variables.

```csharp

public record Book
{

    public int Id { get; set; } = 0; //Auto primary key
    public string Name { get; set; } = string.Empty; //Automatically gets TEXT length 50 I think

    public int AuthorId { get; set; } // this is paired with the one on the bottom
    public Author Author { get; set; } = null!; //Those two are auto foreign keys 
}
```

But as my fans know me, I don't like that approach, I preffer:

```csharp
public record Book
{
    [Key]
    public int Id { get; set; } = 0;

    [MaxLength(50)]
    public string Name { get; set; } = string.Empty;

    [ForeignKey(nameof(Author))]
    public int AuthorId { get; set; }
    public Author Author { get; set; } = null!;

}

```








