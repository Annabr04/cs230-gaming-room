# CS 230 - The Gaming Room: Draw It or Lose It

This repository contains the Java domain model prototype (from Project One) and systems architecture recommendations for multi-platform deployment (Project Three).

## Domain Model (Project One)
The domain logic implements:
- Singleton pattern in `GameService` (only one instance in memory)
- Iterator pattern for unique name checks on games, teams, and players
- Entity base class with inheritance for Game, Team, and Player

Source code is under `src/com/gamingroom/`.

## Systems Architecture Recommendations (Project Three)
Recommended approach for expanding to web and multi-platform:
- **Operating Platform**: Ubuntu Server 24.04 LTS (stable Linux with excellent OpenJDK support)
- **Architecture**: Monolithic Linux kernel with CFS scheduler; Java domain remains platform-independent
- **Storage**: ext4 file system + PostgreSQL for structured game/team/player data
- **Memory**: Virtual memory with demand paging + JVM garbage collection (G1 or ZGC)
- **Distributed Systems**: REST API over HTTPS; shared database when scaling beyond a single process
- **Security**: TLS 1.3, credential hashing (bcrypt/Argon2), least-privilege DB accounts, role-based access

The full Software Design Document is included as `SoftwareDesignDocument.md`.

## How to Run
Import sources into an IDE or compile with `javac` and run `com.gamingroom.ProgramDriver`.

Technology Consultant: Megan Brackat
