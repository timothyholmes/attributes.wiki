### Route: DELETE /v1/player/{player-guid}/

### Processing Steps

1. Validate player guid against account id header
2. Add `archive: true` to player's mongo doc

### Input

params: player-guid

### Output

no response - code 204