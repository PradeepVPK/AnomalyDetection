# AnomalyDetection

A Java application that scans machine telemetry stored in JSON files and writes a report of unusual attribute values. It groups files into batches, reads them with a fixed-size worker pool, and runs a scan at startup and every minute thereafter.

## Run locally

Requires JDK 11 and Maven. Run these commands from the repository root so the application can resolve its input and output paths.

```sh
git clone https://github.com/PradeepVPK/AnomalyDetection.git
cd AnomalyDetection
mkdir -p src/main/resources/input src/main/resources/output
mvn compile exec:java -Dexec.mainClass=ai.asama.AnomalyDetector
```

The report is written to `src/main/resources/output/anomalies.json`. Stop the scheduled process with Ctrl+C.

## Example

If `src/main/resources/input/machine.json` contains the following record:

```json
{"Serial":"demo-001","AgentVersion":"1.2.3"}
```

and this version appears in fewer than five machine files, the output contains this entry:

```json
{"AgentVersion: 1.2.3":["machine.json"]}
```

The detector excludes serial numbers from comparisons. It also applies OS-version checks using expected version ranges and a standard-deviation rule. The output groups matching filenames by flagged attribute and value.

## Tests

```sh
mvn test
```

The Maven test phase runs the JUnit tests and generates a JaCoCo report at `target/site/jacoco/index.html`.

## Source

- [AnomalyDetector.java](src/main/java/ai/asama/AnomalyDetector.java) runs the scheduled scans and writes the report.
- [CreateInputFiles.java](src/main/java/ai/asama/CreateInputFiles.java) generates synthetic machine records.
- [FactFileUpdater.java](src/main/java/ai/asama/FactFileUpdater.java) reads machine attributes into a lookup by value.
