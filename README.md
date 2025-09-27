# DAA1111 — Divide & Conquer (AITU)

Variant build with distinct seeds/parameters and plots. Algorithms: MergeSort (reuse buffer, cutoff 20),
QuickSort (random pivot, smaller-first + cutoff 12), Deterministic Select (MoM5), Closest Pair 2D — all with metrics.

## Build & run
```bash
mvn -q -DskipTests=false test
mvn -q -DskipTests package
java -jar target/DAA1111-1.0-SNAPSHOT.jar --algo mergesort --n 60000 --out results/ms.csv
java -jar target/DAA1111-1.0-SNAPSHOT.jar --algo quicksort --n 60000 --out results/qs.csv
java -jar target/DAA1111-1.0-SNAPSHOT.jar --algo select --n 60000 --out results/select.csv
java -jar target/DAA1111-1.0-SNAPSHOT.jar --algo closest --n 65536 --out results/closest.csv
```
# DAA1111
# DAA1111
