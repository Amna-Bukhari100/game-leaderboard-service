# Game Leaderboard and Achievement Service

## Description
This is a C# backend project implementing a Game Leaderboard with a global leaderboard and an achievement system. The project leverages *Command* and *Observer* design patterns to ensure decoupled, maintainable, and auditable code.

## Features
- Submit player scores via backend API
- View the global leaderboard
- Three achievements are checked immediately after each score submission

## Design Patterns
- *Observer Pattern*: Notifies the Achievement Checker whenever a score is submitted, ensuring decoupling between score submission and achievement evaluation.
- *Command Pattern*: Encapsulates score submission requests, enabling auditability and maintainable request handling.

## Drivers
- *Decoupling*: Separation of concerns between core logic and achievement handling.
- *Auditability*: Score submissions are encapsulated and traceable.
- *Performance*: Efficient handling of leaderboard updates and achievement checks.

## Tech Stack
- C# (.NET 7)
- Visual Studio
