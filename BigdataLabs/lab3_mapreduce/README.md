# Lab 3 — MapReduce WordCount

This project contains a Java MapReduce implementation of WordCount (Hadoop 3.2.0) and Python mapper/reducer scripts for Hadoop streaming.

Files added:
- `src/main/java/edu/ismagi/hadoop/mapreduce/TokenizerMapper.java`
- `src/main/java/edu/ismagi/hadoop/mapreduce/IntSumReducer.java`
- `src/main/java/edu/ismagi/hadoop/mapreduce/WordCount.java`
- `src/main/scripts/mapper.py` and `reducer.py` (for Hadoop streaming)
- `src/main/resources/alice.txt` (sample input)

Build the jar locally (requires Maven):

```powershell
cd "C:\Users\Salah Eddine\Downloads\GI\S3\Big data\lab3\BigdataLabs\lab3_mapreduce"
mvn clean package
```

The built jar will be named `WordCount.jar` in the `target` directory (per `pom.xml` finalName).

Running on a Hadoop cluster (example):

1) Run the Java MapReduce job:

```bash
hadoop jar /path/to/WordCount.jar /path/to/input /path/to/output
```

2) Using Hadoop streaming with the Python scripts:

Find streaming jar on your cluster, e.g. `/opt/hadoop-3.2.1/share/hadoop/tools/lib/hadoop-streaming-3.2.1.jar` then run:

```bash
hadoop jar /opt/hadoop-3.2.1/share/hadoop/tools/lib/hadoop-streaming-3.2.1.jar \
  -files src/main/scripts/mapper.py,src/main/scripts/reducer.py \
  -mapper "python3 mapper.py" \
  -reducer "python3 reducer.py" \
  -input /path/to/inputfile -output /path/to/outputfolder
```

Local test of the streaming pipeline:

```powershell
type src\main\resources\alice.txt | python src\main\scripts\mapper.py | sort | python src\main\scripts\reducer.py
```

Notes:
- Adjust paths for your environment and container file shares.
- If you want, I can run `mvn package` here or create the Jar and help copy it to `/hadoop_project`.
