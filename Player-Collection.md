## Purpose

Holds player meta information

## Example Document

```javascript
{
  _id: 'player-one-guid',
  name: 'Big T',
  email: 'bold@tone.com',
  token: 'xxxxxxxxx', // web token generated from hashed password and secret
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