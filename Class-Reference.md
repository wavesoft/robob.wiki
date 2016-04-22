The more powerful features of roBob are implemented as python classes that you can refer to from the specifications file. Here you can which classes are available for you, along with their expected configuration:

## Access
Access classes help establish a connection to a node (local, remote or virtual).

### `robob.access.ssh`
Run the application on a remote node over SSH.

```yaml
    access:
      - class: robob.access.ssh
        username: user            # [Required] The username to use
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
