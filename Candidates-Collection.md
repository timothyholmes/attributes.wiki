## Purpose

Requests for stat updates. Updates will not be written into the campaign collection until enough votes have been gathered.

## Example Document

For campaign updates:

```javascript
{
  _id: 'candidate-guid',
  campaign_id: 'campaign-guid',
  created_date: ISODate(),
  refresh_date: ISODate(),
  type: 'campaign',
  // value houses the stats to be updated.
  // The objects in the array will have a single
  // key, the guid of the player to be updated. 
  // The object on the single key will be the values
  // to be added to the current player's stats
  value: [
    {
      'player-one-guid': {
        strength: 2
      },
      'player-two-guid': {
        strength: -2
      }
    }
  ],
  reason: 'Player One bested Player Two in 1 on 1 basketball',
  approve: [
    'player-one-guid',
    'player-three-guid',
    'player-four-guid'
  ],
  decline: [
    'player-two-guid'
  ],
  approved: true
}
```

For new attribute requests:


```javascript
{
  _id: 'candidate-guid',
  campaign_id: 'campaign-guid',
  created_date: ISODate(),
  refresh_date: ISODate(),
  type: 'attribute',
  value: [
    'kicking',
    'running'
  ],
  reason: 'We play a lot of soccer',
  approve: [
    'player-one-guid',
    'player-three-guid',
    'player-four-guid'
  ],
  decline: [
    'player-two-guid'
  ],
  approved: true
}
```