### Route: PUT /v1/campaign/

### Processing Steps

Initialize campaign document with default values. Return created guid.

### Input

Payload:

```javascript
{
  name: 'Campaign Name' // required
}
```

### Output

```javascript
{
  _id: 'campaign-guid'
}
```