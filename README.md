# Transportation Network

A Java console program that models travel between Turkish cities over highways, airways and railways as a graph, and answers route queries with depth-first search.

## Network

Four cities (Istanbul, Ankara, Izmir, Erzurum) are connected by three transport types. Each type is stored as an adjacency matrix in `CityGraph`. The connections are defined in `Main.addConnections()`.

## Queries

Queries are read from `query.inp`, one per line:

| Query | Format | Finds | Output |
| --- | --- | --- | --- |
| **Q1** | `Q1 <from> <to> <highways> <airways> <railways>` | A route that uses the given number of each transport type | `out1.txt` |
| **Q2** | `Q2 <from> <to> <stops>` | All routes with exactly that many intermediate cities | `out2.txt` |
| **Q3** | `Q3 <from> <to> <H\|A\|R>` | A route that uses only one transport type | `out3.txt` |

Example `query.inp`:

```
Q1 Istanbul Ankara 1 0 1
Q2 Istanbul Erzurum 1
Q3 Ankara Erzurum A
```

City names must match the names in `Main.addConnections()` exactly (for example `Istanbul`, without the Turkish `İ`).

Example `out1.txt`:

```
[Query 1] Path from Ankara to Erzurum with counts: Highway=1, Airway=0, Railway=1
Ankara H Izmir R Erzurum
```

## Running

Run from the `Transportation/` folder so the program finds `query.inp`:

```bash
cd Transportation
javac -d out src/*.java
java -cp out Main
```

Requires JDK 14 or later (the code uses switch expressions).

## Notes

- `transportation_network.inp` shows the network in matrix form for reference; the program itself uses the connections in `Main.java`.
- The start and destination cities of the last line in `query.inp` are used for all three queries.

## Project structure

```
Transportation/
├── src/
│   ├── Main.java        # Reads queries and builds the network
│   └── CityGraph.java   # Adjacency matrices and the three DFS queries
├── query.inp
├── transportation_network.inp
└── out1.txt, out2.txt, out3.txt
```
