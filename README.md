# Shared pit box queue

How long will a second car wait if both drivers pit together?

For one pit box, enter arrivals in seconds on a shared clock. The crew becomes available after service plus reset time. The clock starts at zero. The simulator handles a queue of any length and preserves input order for simultaneous arrivals.

## Try it

Use Python 3.10 or later. All calculations run locally with the standard library.

```sh
python double_stack.py
python double_stack.py example.csv
python -m unittest -v
```

Copy [example.csv](example.csv) to try another scenario. Pass its path as the first argument.
The parser accepts UTF-8 CSV, ignores extra named columns and rejects duplicate headers,
missing measurements and non-finite numbers. Input errors go to stderr with exit code 2.

## Input

| Column | Accepted values |
| --- | --- |
| `car` | non-empty text |
| `arrival_s` | zero or more |
| `service_s` | positive number |
| `reset_s` | zero or more |

## Example result

```json
{
  "visits": [
    {
      "car": "A",
      "wait_s": 0.0,
      "release_s": 15.0
    },
    {
      "car": "B",
      "wait_s": 2.0,
      "release_s": 18.2
    },
    {
      "car": "C",
      "wait_s": 0.0,
      "release_s": 23.7
    }
  ],
  "queue_loss_s": 2.0
}
```

The example uses synthetic data. This independent F1 engineering exercise makes no claim about an actual team or race.
