## Purpose

Houses valid attributes for a particular campaign. Players will be able to vote to add attributes to the list.

## Example Document

```javascript
{
  _id: 'document_id',
  campaign_id: 'campaign-guid',
  created_date: ISODate(),
  refresh_date: ISODate(),
  valid_attributes: [
    'strength',
    'wisdom',
    'speech'
  ]
}
```