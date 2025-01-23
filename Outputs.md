Data from the model is send to output writers, defined by a routing configuration:

```yaml
routing
  - decoder_index: 0
    domain: 0
    outputs :
      - <output type1>:
          <options>
      - <output type2>:
          <options>
```