### Route: PUT /v1/campaign/{campaign_id}/player/{player_id}/

### Process

1.) Confirm player is not already in the campaign
2.) Validate attributes against valid_attributes on campaign doc
3.) Validate cumulative attribute total is less than new player cap; 20
4.) Add player to campaign document
5.) Add initialization to player's history document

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

no response - 204