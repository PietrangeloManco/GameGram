# GameGram

I built GameGram as a desktop social network for videogames in the context of the Large Scale and Multi-Structured Databases course. The idea was to combine a Java desktop client with both Neo4j and MongoDB, using the strengths of each database model inside the same application.

## What I Built

GameGram lets users:

- register and log in,
- browse videogames,
- like games,
- write and read reviews,
- discover new games through other users,
- analyze trends and activity through dedicated views.

## Architecture

I built the project as a Java desktop application and used:

- Java and JavaFX for the client application,
- MongoDB for document-oriented storage,
- Neo4j for graph-oriented social relationships and queries.

The repository also includes CSV data and a MongoDB dump that support the project setup.

## Repository Contents

- `src/main/java/`: application source code.
- `pom.xml`: Maven project configuration.
- `users.csv`, `games.csv`, `reviewWithAuthor.csv`: dataset files used in the project.
- `dumpsMongoDB.zip`: MongoDB dump.

## How To Run

1. Install JDK 17 and Maven.
2. Start MongoDB on `localhost:27017`.
3. Start Neo4j on `localhost:7687`.
4. Adjust credentials if your local services differ from the hardcoded defaults in the driver classes.
5. Launch the application with:

```bash
mvn clean javafx:run
```

## Notes

- The current source code expects a local MongoDB instance and a local Neo4j instance.
- This repository reflects the course project exactly as I built it, including the desktop-first architecture and the dual-database design.
