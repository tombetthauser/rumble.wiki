# Schema

## `users`
```javascript
{
  id: integer,
  username: string,
  email: string,
  password_digest: string,
  profile_pictures: ["aws://main.jpg"],
  match_requests: [
    { id: matchrequest.id, liked: bool }
  ]
  matches: [match_ids], 
  conversations: [conversation_ids],
  created_at: datetime
}
```

## matchrequest
```javascript
{
  predator: (logged in user)
  prey: (who logged in user is looking at)
  liked: true/false
}
```

if user1.matchrequests.liked.incl(user2) && user2.matchreqs.liked.incl(user1) {
  //trigger match
}

## `matches`
```javascript
{
  id: integer,
  created_at: datetime
}
```

```javascript
{
  username: string,
  email: string,
  password_digest: string,
  profile_pictures: ["aws://main.jpg"],
  matches: [match_ids], 
  conversations: [conversation_ids]
}
```