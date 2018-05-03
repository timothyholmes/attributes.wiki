### Route: GET /v1/player/{player-guid}/

### Processing Steps

1. Validate player guid against account id header
2. Get requested document
3. Strip non display properties

### Input

params: player-guid

### Output

```javascript
{
  _id: 'player-one-guid',
  name: 'Big T',
  email: 'bold@tone.com',
  history: {
    campaign-guid: [
      {
        date: ISODate(),
        reason: 'Read a book',
        change: {
          wisdom: 2
        }
      },
      {
        date: ISODate(),
        reason: 'Got a date',
        change: {
          speech: 2
        }
      },
      {
        date: ISODate(),
        reason: 'Slept all day',
        change: {
          strength: -1
        }
      }
    ]
  }
}
```