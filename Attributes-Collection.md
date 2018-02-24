## Purpose

Houses valid attributes for a particular campaign. Players will be able to vote to add attributes to the list.

## Example Document

```javascript
{
  _id: 'campaign-guid', // since there's a one to one between campaigns
                        // and attributes, they will share keys
  created_date: ISODate(),
  refresh_date: ISODate(),
  valid_attributes: [
    'strength',
    'wisdom',
    'speech'
  ]
}
```