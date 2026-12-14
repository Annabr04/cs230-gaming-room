**Software Design Document**

*Draw It or Lose It -- Web-Based Game Application*

*Prepared for The Gaming Room by Creative Technology Solutions*

Technology Consultant: Megan Brackat

# Executive Summary

The Gaming Room needs a web-based version of its existing Android game, Draw It or Lose It, so the same experience can be offered on multiple platforms. The game is loosely based on the classic television show Win, Lose or Draw. Teams try to identify a puzzle while stock drawings are revealed over a one-minute round. If the drawing team does not guess correctly, other teams receive a short opportunity to answer.

The solution presented here is a clean domain model written in Java that can later be placed behind a web service. A single GameService instance manages all games, teams, and players. Each game can contain one or more teams, and each team can contain multiple players. Game and team names must be unique so users can check availability before choosing a name. Unique numeric identifiers are assigned to every game, team, and player. The design keeps the core rules independent of any particular user interface, which simplifies later deployment as a web application.

Critical information for the client: the software design is complete enough to begin implementation and testing. Hardware and hosting decisions should wait until the web architecture is chosen, because those choices depend on the final software design. A quality-assurance tester should verify that duplicate names are rejected and that only one GameService instance exists before the prototype moves into a web environment. The three updates applied to the Project One Milestone code (full singleton, iterator-based uniqueness checks, and Entity inheritance) directly satisfy the stated requirements and are ready for review.

# Design Constraints

The following constraints shape development of the game application for a web-based distributed environment:

- Only one instance of the game-management service may exist in memory. This is achieved with the singleton pattern so that all clients share the same set of games and identifiers.
- Game names and team names must be unique. Players must also have unique names within their team. Uniqueness is enforced at the moment of creation by searching the existing collection.
- A game supports one or more teams; each team supports multiple players. The object model must express these one-to-many relationships clearly.
- The finished application must be accessible from web browsers on desktop and mobile devices, so the domain logic must remain independent of any single platform.

Implications for application development: the singleton constraint simplifies identity management and avoids conflicting game lists, but it will require additional planning (for example session affinity or a shared store) if the service is later scaled across multiple servers. Checking uniqueness with an iterator keeps the internal collections private and produces a predictable public API that is easy to call from a web controller. Because the domain classes contain no user-interface code, the same logic can be reused by a web front end, a mobile web view, or a future native wrapper. These constraints therefore guide both the current prototype and the later distributed web deployment.

# Domain Model

The domain model is based on the UML class diagram supplied with the Project One Milestone and has been extended to meet the full software requirements. The original diagram shows GameService associated with zero or more Game objects, Game containing an identifier and a name, and ProgramDriver using SingletonTester. The completed model adds the Entity base class and the Team and Player classes required by the client.

## Class Descriptions and Relationships

Entity is the base class. It holds the common attributes id and name together with the corresponding accessor methods. Introducing Entity centralizes identity handling and removes duplicated code.

Game extends Entity. A Game is associated with zero or more Team objects (one-to-many). The relationship matches the 0..* association shown between GameService and Game in the original UML and extends the same idea to teams.

Team extends Entity. A Team is associated with zero or more Player objects (one-to-many).

Player extends Entity. A Player belongs to exactly one Team.

GameService owns the collection of Game instances and assigns the next unique identifier for games, teams, and players. ProgramDriver creates the initial games and then delegates to SingletonTester, exactly as indicated by the “uses” relationship in the milestone UML.

## Object-Oriented Programming Principles

- Inheritance: Game, Team, and Player inherit the id and name attributes and their accessors from Entity. This fulfills the requirement that every entity has a unique identifier and a name while keeping the code DRY.
- Encapsulation: The lists of games, teams, and players are private. External code can only add or retrieve entities through well-defined methods, protecting the internal collections.
- Polymorphism: Each subclass overrides toString so that printing an object produces a clear, type-specific description.
- Singleton pattern: GameService guarantees that only one instance exists in memory, satisfying the client’s explicit requirement and matching the singleton intent of the original UML.
- Iterator pattern: When a game, team, or player is added, an iterator walks the existing collection to confirm the name is not already in use. This meets the uniqueness requirement without exposing the underlying list.

Together these principles produce a compact, maintainable domain model that meets every software requirement efficiently and is ready for integration into a web-based distributed system.

# Testing and Quality Assurance

The ProgramDriver and SingletonTester classes provide an immediate way to exercise the prototype. A quality-assurance tester should run the application and confirm three behaviors: (1) repeated calls to GameService.getInstance return the identical object, (2) adding a game or team whose name already exists returns the existing instance rather than creating a duplicate, and (3) every entity receives a unique numeric identifier. All production code follows standard Java naming conventions and includes concise inline comments that explain the purpose of each method, supporting readability and future maintenance.

# Recommendations

The following recommendations address the systems architecture requirements for expanding Draw It or Lose It across multiple computing environments while preserving the independent domain model.

## Operating Platform

Recommend Ubuntu Server 24.04 LTS running on a cloud virtual machine (for example AWS EC2, Google Compute Engine, or a comparable provider) as the primary operating platform. Ubuntu provides a stable, widely supported Linux environment with excellent Java runtime support through OpenJDK. This choice allows the Java domain model and a future web service (Spring Boot or similar) to run reliably while remaining free of licensing costs and compatible with containerization via Docker if horizontal scaling becomes necessary later. The same domain classes can continue to be tested and packaged on any platform that supplies a compatible JVM.

## Operating Systems Architectures

Ubuntu Server uses a monolithic Linux kernel architecture. The kernel manages processes, memory, device drivers, and the file system in a single address space, which yields strong performance for server workloads. Process scheduling is handled by the Completely Fair Scheduler (CFS). The user-space environment is based on the GNU toolchain and systemd for service management. Because the game domain logic lives in Java, it is insulated from most kernel details and can be deployed unchanged on other Linux distributions or even on Windows Server if a future client requirement demands it. The recommended platform therefore offers both a concrete, production-ready architecture and a clear path for multi-platform expansion.

## Storage Management

For persistent storage of game state, teams, and player information, recommend a combination of the ext4 file system for local disk storage and PostgreSQL for structured relational data. Ext4 is the default file system on Ubuntu and provides reliable journaling, large file support, and mature tooling. PostgreSQL offers ACID compliance, strong concurrency control, and native support for JSON when flexible game-session data is needed. Database connection pooling (for example HikariCP) should be used so that the singleton GameService or a future web-tier service can safely share connections. Backups can be performed with pg_dump and file-system snapshots.

## Memory Management

The recommended Ubuntu platform uses virtual memory with demand paging. Physical RAM is allocated on demand and unused pages can be swapped to disk. The Java Virtual Machine that hosts the GameService and future web application applies its own automatic memory management through garbage collection (GC). Modern OpenJDK collectors such as G1 or ZGC keep pause times low for interactive game sessions. Heap size can be tuned with -Xms and -Xmx flags so that the singleton service and concurrent game instances remain responsive under expected load. Operating-system page cache further accelerates repeated reads of static game assets.

## Distributed Systems and Networks

To let Draw It or Lose It communicate across desktop browsers, mobile browsers, and potential native wrappers, expose the domain logic through a RESTful web service running on the Ubuntu server. Clients communicate over HTTPS using standard HTTP methods. The network layer relies on TCP/IP; load balancers or reverse proxies (Nginx) can distribute traffic if multiple server instances are introduced. Because the original singleton constraint exists only inside a single process, a shared database or distributed cache becomes necessary when the service is scaled horizontally. Network partitions or temporary outages should be handled with retries, circuit breakers, and clear client-side error messages so that a brief connectivity loss does not corrupt game state.

## Security

Protect user information with transport-layer security (TLS 1.3) for all traffic between clients and the server. Store only the minimum necessary player data and hash any credentials with a strong algorithm such as bcrypt or Argon2. Ubuntu’s built-in firewall (ufw) and regular security updates reduce the attack surface. Role-based access can be enforced at the web-service layer so that only authorized participants can join or modify a game. Database connections should use TLS and least-privilege accounts. These measures keep player names, game results, and any future account information confidential both at rest and in transit across the various platforms.

*End of Software Design Document*