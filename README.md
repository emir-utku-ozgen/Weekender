# Weekender 🚆

> "My class ends Friday at 2 pm, I have €60, and I need to be back Sunday evening. Where can I go?"

**Weekender** is a route engine written from scratch on real public transport data (GTFS). Given a starting point, a time window and a budget, it aims to find the places you can reach and get back from over a weekend. The engine is plain Java with no routing library. A web app with a map is planned on top of it.

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?logo=openjdk&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit-5-25A162?logo=junit5&logoColor=white)
![Data: GTFS](https://img.shields.io/badge/data-GTFS-1F6FEB)
![Status: in progress](https://img.shields.io/badge/status-in%20progress-yellow)

---

## ✨ What it does today

- **Reads GTFS:** `stops.txt`, `stop_times.txt`, `trips.txt`, `calendar.txt` and `calendar_dates.txt`.
- **Builds connections:** turns consecutive `stop_times` rows into individual connections (from A to B, departing at this time, arriving at that time) and sorts them by departure time.
- **Handles service calendars:** works out which days each trip runs, including `calendar_dates` exceptions, and builds a multi-day timetable with absolute timestamps, so overnight connections are handled correctly.
- **Connection Scan Algorithm (CSA):** answers "If I leave A at time X, when is the earliest I can reach B?" and reconstructs the trips and transfers along the way.
- **Estimates prices:** computes the straight-line (haversine) distance between stops and applies a flat rate per km (currently €0.15/km) to estimate the cost of a route.
- **Measures speed:** prints how many milliseconds the CSA run takes.

## 🧠 How it works

```
GTFS files ──► GtfsReader ──► list of connections
                                     │
                     TripCalendar ◄──┘  (which trip runs on which day?)
                          │
                          ▼
             Multi-day timetable (sorted by departure)
                          │
                          ▼
                    JourneyPlanner
                    ├─ Csa            → earliest arrival + route
                    └─ PriceEstimator → estimated price
                          │
                          ▼
                    RoutePrinter → console output
```

**The idea behind CSA is simple:** all connections are sorted by departure time once and scanned from start to finish in a single pass. If the departure stop of a connection can be reached before it leaves, the connection can be taken, and the earliest arrival at its destination stop is updated if it improves. No graph and no priority queue, just an array and one loop. Source: Dibbelt et al., *Intriguingly Simple and Fast Transit Routing* (2013).

## 📁 Project structure

```text
Weekender/
├── src/
│   ├── Main.java             # Runs the sample scenario
│   ├── GtfsReader.java       # Reads the GTFS files
│   ├── GtfsTime.java         # Parses and formats GTFS times such as "25:10:00"
│   ├── Connection.java       # One connection: from, to, departure, arrival, trip
│   ├── Calendar.java         # A calendar.txt row (weekdays, date range)
│   ├── TripCalendar.java     # Trip → days it runs, multi-day timetable
│   ├── Csa.java              # Connection Scan Algorithm and route reconstruction
│   ├── CsaResult.java
│   ├── JourneyPlanner.java   # CSA + price estimate → Journey
│   ├── Journey.java
│   ├── StopLocation.java     # Stop coordinates
│   ├── Distance.java         # Haversine distance
│   ├── PriceEstimator.java   # Distance-based price estimate
│   └── RoutePrinter.java     # Prints the route to the console
├── test/                     # JUnit 5 tests
├── notlar/                   # Research notes
└── data/                     # GTFS data (not committed)
```

## 🛠️ Setup

**Requirements:** Java 17 or newer (the code uses records). There is no build tool; everything compiles with plain `javac`.

### 1. Download the GTFS data

The sample scenario uses Germany's long-distance rail feed from gtfs.de (`fv_free`). The data is large, so it is not committed to the repo.

```bash
mkdir -p data/de-fv
curl -L -o fv.zip https://download.gtfs.de/germany/fv_free/latest.zip
unzip fv.zip -d data/de-fv
```

### 2. Build and run

```bash
javac -d out src/*.java
java -cp out Main
```

The output lists each leg of the route found, the arrival time, the estimated price and how long CSA took.

> [!NOTE]
> The date range and the origin and destination stops in `Main.java` are hard-coded for now. The stop numbers are internal indices assigned while reading, not GTFS stop IDs. If the feed you download doesn't cover those dates, you'll see "Rota Bulunamadı" (route not found). In that case, move `rangeStart` and `rangeEnd` to days the feed covers.

### 3. Run the tests

The tests use JUnit 5. Download the [JUnit Platform Console Standalone](https://central.sonatype.com/artifact/org.junit.platform/junit-platform-console-standalone) jar, then:

```bash
javac -d out -cp junit-platform-console-standalone.jar src/*.java test/*.java
java -jar junit-platform-console-standalone.jar execute -cp out --scan-classpath
```

## 🗺️ Roadmap

### Phase 0: Understand
- [x] Study the GTFS files (stops, trips, stop_times, calendar)
- [x] Read a summary of the Connection Scan Algorithm paper
- [ ] Answer the 3 questions in `notlar/gun1.md`

### Phase 1: Read the data
- [x] Download GTFS data → `data/`
- [x] Set up the Java project
- [x] Read `stops.txt`
- [x] Read `stop_times.txt` → build the connection list, sorted by departure time
- [x] Support `calendar` and `calendar_dates`

### Phase 2: The engine 🧠
- [x] CSA: "If I leave A at time X, when is the earliest I can reach B?"
- [x] Print which trains and transfers the route uses
- [ ] All destinations: "If I leave A at time X, WHERE can I get to?"
- [x] Measure speed (milliseconds)

### Phase 3: Weekender rules
- [ ] Return guarantee: "Can I be back by Sunday evening?"
- [ ] Spend at least X hours at the destination
- [x] Price estimate (distance-based)
- [ ] Budget filter: "destinations under €60"

### Phase 4: Web app 🖥️
- [ ] API with Spring Boot
- [ ] HTML/JS + Leaflet map
- [ ] Show results on the map

### Phase 5: Polish
- [ ] Search by stop name instead of internal indices
- [ ] Data from more than one country
- [ ] Implement RAPTOR and compare it with CSA
- [ ] Deploy online

## 📄 Data & credits

- Timetable data: [gtfs.de](https://gtfs.de), CC BY 4.0. *Schedule data generated by gtfs.de.*
- Algorithm: Julian Dibbelt, Thomas Pajor, Ben Strasser, Dorothea Wagner, *Intriguingly Simple and Fast Transit Routing* (SEA 2013).

---

<div align="center">

**Emir Utku Özgen** · [`emir-utku-ozgen/Weekender`](https://github.com/emir-utku-ozgen/Weekender)

</div>
