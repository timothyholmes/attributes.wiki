### Route: PUT /v1/campaign/{campaign_id}/player/{player_id}/stats/

### Process

1. Validate attributes
2. Update player object in campaign

### Input

Payload:

```javascript
{
  name: 'Player One',
  stats: {
    wisdom: 3,
    strength: 3,
    speech: 2
  }  
}
```

### Output

no response - code 204
