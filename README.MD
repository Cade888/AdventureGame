# AdventureGame

A C# console adventure built in ten increments for COMP2400. Explore the dungeon, manage light and inventory, and recover the Treasure.

## Run locally

With Git and the .NET 10 SDK installed, clone the repository and run the following commands from the `AdventureGame` folder. Replace `YOUR-USERNAME` with the repository owner's GitHub username.

```powershell
git clone https://github.com/YOUR-USERNAME/AdventureGame.git
cd AdventureGame
dotnet restore
dotnet build
dotnet test
dotnet run --project src/AdventureGame
```

The console game is also directly runnable as a framework-dependent build. To publish it locally, run `dotnet publish src/AdventureGame -c Release -o publish` and then `dotnet publish/AdventureGame.dll`.

## Commands

- `GO EAST`, `GO NORTH`, `GO SOUTH`, `GO WEST`
- `LOOK`, `INVENTORY`, `QUIT`
- `TAKE <item>`, `DROP <item>`, `USE <item> [ON <target>]`
- `OPEN <object>`, `INTERACT <object>`

Use fresh runs to demonstrate victory, Grue defeat, Goblin defeat, voluntary quit, safe retreat, and Lamp reactivation. See [RTM.MD](RTM.MD) for implementation and verification evidence.

## Lesson history

```powershell
git log --oneline --reverse
```
