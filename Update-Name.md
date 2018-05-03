### Route: PUT /v1/player/{player-guid}/name/

### Processing Steps

1. Validate player guid against account id header
2. Update name in mongo to reflect payload

### Input

payload:

```javascript
{
  name: 'new name'
}
```

### Output

no response - code 204