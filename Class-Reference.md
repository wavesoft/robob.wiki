The more powerful features of roBob are implemented as python classes that you can refer to from the specifications file. Here you can which classes are available for you, along with their expected configuration:

## Access
Access classes help establish a connection to a node (local, remote or virtual).

### `robob.access.ssh`
Run the application on a remote node over SSH.

```yaml
    access:
      - class: robob.access.ssh
        username: user            # [Required] The username to use
        host: hostname            # [Optional] Override hostname 
        password: pass            # [Optional] The keyboard-interactive password
        key: /path/to/keyfile     # [Optional] Path to the private key file
```

### `robob.access.local`
Run the application on the machine that started robob.

```yaml
    access:
      - class: robob.access.local
```

## Aggregate
Aggregate classes summarize the values of the metrics collected over time.

### `robob.aggregate.avg`
Calculate the average of all the values.

```yaml
    aggregate:
      - class: robob.access.avg
        title: "(Avg)"            # [Optional] Title of the new metric
```

### `robob.aggregate.min`
Calculate the minimum of all the values.

```yaml
    aggregate:
      - class: robob.access.min
        title: "(Min)"            # [Optional] Title of the new metric
```

### `robob.aggregate.max`
Calculate the maximum of all the values.

```yaml
    aggregate:
      - class: robob.access.max
        title: "(Max)"            # [Optional] Title of the new metric
```

### `robob.aggregate.count`
Count how many times this metric was encountered.

```yaml
    aggregate:
      - class: robob.access.count
        title: "(Count)"          # [Optional] Title of the new metric
```

### `robob.aggregate.sum`
Calculate the sum of all individual metrics.

```yaml
    aggregate:
      - class: robob.access.sum
        title: "(Sum)"            # [Optional] Title of the new metric
```

## Parser
Parser classes are responsible for reading the application's output and extracting the metrics being observed.

### `robob.parser.split`
Simple parser that splits lines using a given delimited and returning the columns of interest. This is particularly useful on parsing outputs of tabular data.

```yaml
    parser:
      - class: robob.parser.split
        separator: "\s"             # [Optional] The regex expression to split columns with
        anchor: ""                  # [Optional] Expression to reset line counter to 0
        match:
          - name: sample            # Match on exact line/column
            line: 1
            col: 1
          - name: sample2           # Match column X on every line
            col: 1
          - name: sample3           # Get the column X of a line that contains
            anchor: "name:"         # the given string anchor
            col: 1
```

### `robob.parser.regex`
Advanced parser that tries to match a regular expression on each input line.

Each metric is defined using the named group sytnax : `(?<name> ... )` as defined in [Python re reference](https://docs.python.org/2/library/re.html#regular-expression-syntax).

```yaml
    parser:
      - class: robob.parser.regex
        match:
          - "^.*?bandwidth: (?P<metric_name>[0-9\\.]+).*$"
```


