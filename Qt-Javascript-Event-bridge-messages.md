Events sent from Qt to Javascript:

## For GC stats

```yaml
{
event_type: gc_stats,
timestamp: <time_in_milliseconds>,
payload: {
  ...
  ...
  }
}
```

## For GC start

```yaml
{
event_type: gc_start
timestamp: <time_in_milliseconds>
}
```

## for GC end

```yaml
{
event_type: gc_end
timestamp: <time_in_milliseconds>
}
```

## Gross object stats

```yaml
{
event_type: object_stat,
timestamp: <time_in_milliseconds>,
payload: {
  "String": 1000,
   "Foo": 40
  }
}
```

