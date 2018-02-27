## Purpose

Houses Campaign Information, stats information for players.

## Example Document

```javascript
{
  _id: 'campaign-guid',
  name: 'Campaign Name',
  completed: false,
  created_date: ISODate(),
  refresh_date: ISODate(),
  valid_attributes: [
    'strength',
    'wisdom',
    'speech'
  ],
  players: [
    {
      player_id: 'player-one-guid',
      active: true,
      stats: {
        wisdom: 3,
        strength: 2,
        speech: 7
      }
    },
    {
      player_id: 'player-two-guid',
      active: false,
      stats: {
        wisdom: 2,
        strength: 6,
        speech: 4
      }
    }
  ]
}
```