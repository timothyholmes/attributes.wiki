### Route: PUT /v1/player/

### Processing Steps

1. Generate web token based on hashed password
2. Ensure email is not already in use
3. Generate guid for player
4. Write player
5. Return guid

### Input

payload: 

```javascript
{
  name: 'Big T', // required
  email: 'bold@tone.com', // required
  password: 'xxxxxxxx' // required - login strategy to be determined
}
```

### Output

```javascript
{
  _id: 'player-one-guid'
}
```