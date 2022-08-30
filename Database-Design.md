# Possible design for database based upon MongoDB documentation

* User collection: 
On Initial application load can query for the 40 most recent messages within the User collection and load the users chat rooms(should set a limit on how many chat rooms a user can create). Additional messages will be queried from the Message collection. 
<br/>

```

{ 
  username:{
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true
    },
    messages: {
        type: [String],
    },
    chatRooms: {
        type: [Number]
    }
    password: {
        type: String,
        required: true
    },
    createdAt: {
        type: Date,
        default: Date.now()
    }
}

```
