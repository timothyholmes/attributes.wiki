## Purpose

Holds player meta information

## Example Document

```javascript
{
  _id: 'player-one-guid',
  display_name: 'Big T',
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