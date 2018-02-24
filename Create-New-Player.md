### Route: PUT /v1/player/

### Processing Steps

Initializes player profile, adds player to campaign(s) with given values.

### Input

payload: 

```javascript
{
  name: 'Big T', // required
  campaigns: [
    {
      'campaign-guid': {
        wisdom: 2,
        strength: 2,
        speech: 6
      } // combined attribute values must be below initial limit of 10
    }
  ] // required
}
```

### Output

```javascript
{
  _id: 'player-one-guid'
}
```