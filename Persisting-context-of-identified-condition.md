The condition's context persistence was driven by a need to provide API for RunInfo tool.

This is achieved with following tables:
* condition - one of the basic tables in DAQExpert holding identified condition entries, 
* condition_context_map - the table representing the map structure (key-value pairs where key is string and value is a set of values)
* condition_context - the table informing what type of context is it (O: object, S: statistic). Based on this information one know in which table to find the context details. This table corresponds to base class in the hierarchy of condition context.
* condition_context_object - the table used in case of object context, informing what type of objects are in the context (FED, RU, Subsystem etc)
* condition_context_object_value - the table holds the identifier of a object, usually it's id for FEDs, hostname for RUs etc.
* condition_context_statistic - the table holds the statistical information in case of statistical context.

```
condition
+----+-------------------------------+-------------------------------------------------------------------+
| id | title                         | substring                                                         |
|----+-------------------------------+-------------------------------------------------------------------|
| 20 | Out of sequence data received | Run blocked by OOS data from FED 747 received by RU ru-c2e15-28-01|
| 21 | FED deadtime due to DAQ       | FED 773 has a deadtime 100%, due to DAQ backpressure 100%. The thr|
+----+-------------------------------+-------------------------------------------------------------------+
```

```
condition_context_map
+----------------+--------------+---------------+
| condition_id   | context_id   | context_key   |
|----------------+--------------+---------------|
| 21             | 20           | DEADTIME      |
| 21             | 19           | BACKPRESSURE  |
| 21             | 18           | PROBLEM-FED   |
| 20             | 8            | PROBLEM-FED   |
| 20             | 10           | PROBLEM-RU    |
+----------------+--------------+---------------+
```

```
condition_context
+------+--------+
| id   | type   |
|------+--------|
| 8    | O      |
| 10   | O      |
| 18   | O      |
| 19   | S      |
| 20   | S      |
+------+--------+
```

```
condition_context_object
+------+--------------+
| id   | objecttype   |
|------+--------------|
| 8    | FED          |
| 10   | RU           |
| 18   | FED          |
+------+--------------+
```

```
condition_context_object_value
+---------------------+--------------------+
| context_object_id   | value              |
|---------------------+--------------------|
| 8                   | 774                |
| 10                  | ru-c2e15-28-01.cms |
| 18                  | 773                |
+---------------------+--------------------+
```

```
condition_context_statistic
+------+-------+-------+-------+--------+
| id   | avg   | min   | max   | unit   |
|------+-------+-------+-------+--------|
| 19   | 100.0 | 100.0 | 100.0 | %      | <- usually if value changes over time the min != max != avg
| 20   | 100.0 | 100.0 | 100.0 | %      | 
+------+-------+-------+-------+--------+
```