
### `name:`
The machine-readable name of the test

```yaml
name: mytest
```

### `title:`
The human-readable title of the test

```yaml
title: My Test
```

### `notes:`
One or more notes to include on the final report. This has no effect on the test.

```yaml
notes:
  Author: Ioannis
  Scope: Bandwidth measurements
```

### `metrics:`
Which metrics is the test observing. These metrics will be included on the final report. You can specify various configuration options for each metric in order to properly format it's value.

While the test runs, roBob collects a series of values along with their timestamp that are later processed by an aggregator class in order to produce the final value of each metric. Refer to [Aggregate Classes](Class-Reference#Aggregate) for more details regarding the possible values of the `aggregate` property.

By default roBob will calculate the average of the values.

```yaml
metrics:
  - name: metric1      # [Required] Metric name
    prefix: si|iec     # [Optional] Apply SI prefix (kilo,mega,...)
                       #            or IEC (kibibyte,mibibyte,...) 
    units: ""          # [Optional] The units of this metric
    scale: 1.0         # [Optional] Multiply final result by this
    initial: 0         # [Optional] The initial value of this metric
    dec: 2             # [Optional] In case of float values, the number of decimals
    showunits: false   # [Optional] Set to 'true' to show units on every occurance
                       #            of this metric rather than only in the title.
    aggregate: []      # [Optional] One or more aggregation objects fo this metric
```

### `test-cases:`
Defines the test cases to run. The final test-cases will be calculated as the product of the individual test-cases specified in this entry. For example, the following will create 6 test cases: (1024,1), (1024,2), (2048,1), (2048,2) etc..

```yaml
test-cases:
   message_size: [ 1024, 2048, 4096 ]
   interval: [ 1, 2 ]
```

### `nodes:`
Defines the machines involved in the test:

Refer to [Access Classes](Class-Reference#Access) for more details regarding the possible values of the `access` property.

```yaml
machines:
  - name: machine1     # [Required] Machine name
    host: 192.168.1.1  # [Required] Hostname or IP of the machine
    access: [ ]        # [Required] One or more access mechanisms
```

### `applications:`
Defines the applications being controlled by the test:

```yaml
apps:
  - name: app1        # [Required] App name
    binary: /path/to  # [Required] Path to application binary
    args: [ ]         # [Optional] An array of arguments to pass to the binary
    parser: parser1   # [Optional] The name of the output parser to use
    parsers: [ ]      # [Optional] An array of output parsers to use
```

### `parsers:`
Defines the parsers and configures them in order to parse the application output and update the metrics accordingly.

```yaml
apps:
  - name: app1        # [Required] App name
    binary: /path/to  # [Required] Path to application binary
    args: [ ]         # [Optional] An array of arguments to pass to the binary
    parser: parser1   # [Optional] The name of the output parser to use
    parsers: [ ]      # [Optional] An array of multiple parsers to use
```

### `streamlets:`
Defines small scripts that runs in parallel with the monitored application and collects additional information that can be parsed with a separate parser. Each streamlet is a shell script that should run infinitely and will be interrupted when the main application exits.

There is already a [collection of streamlets available](Streamlets)

```yaml
streamlets:
  - name: streamlet1   # [Required] Streamlet name
    script: |          # [Required] The contents of the script to run
       while true; do
          uptime
          sleep
       done
    title: Streamlet 1 # [Optional] Human-readable streamlet name
    parser: parser1   # [Optional] The name of the output parser to use
    parsers: [ ]      # [Optional] An array of multiple parsers to use
```

