### Route: PUT /v1/player/{player-guid}/history/

### Processing Steps

1. Validate player guid against account id header
2. Add history from payload to history array in mongo

### Input

payload:

```javascript
{
  date: ISODate(),
  reason: 'Got a date',
  change: {
    speech: 2
  }
}
```

### Output

no response - code 204