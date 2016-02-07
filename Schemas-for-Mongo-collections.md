## What are schemas

Parties seems to be a collection with fixed schema, which means you want to have certain fields of certain types there, and be sure that all mandatory fields are non-empty or automatically filled. There's a constellation of packages to wrap collections with schemas and to even generate CRUD forms for them. Those are

1. [aldeed:simple-schema](https://github.com/aldeed/meteor-simple-schema),
2. [aldeed:collection2](https://github.com/aldeed/meteor-collection2),
3. [aldeed:autoform](https://github.com/aldeed/meteor-autoform).

You can install them as easily as

```bash
$ meteor add aldeed:simple-schema aldeed:collection2 aldeed:autoform
```

And then wrap your collection around the new schema, like this

```javascript
Parties = new Mongo.Collection('parties');

Party = new SimpleSchema({
  name: {
    type: String,
    optional: false
  },
  description: {
    type: String,
    optional: true
  },
  organizer: {
    type: String,
    optional: false
  },
  attendees: {
    type: [String],
    optional: true
  },
  date: {
    type: Date,
    optional: false
  },
  style: {
    type: Object,
    optional: true
  }
});
```

You can have as many fields as you like. The `_id` field doesn't have to be declared explicitly. You can see that each field has type, and collection2 will check if a new entry you're trying to insert has properties of the same types, and throw an error if any of them is not. The `optional` attribute is quite intuitive. There are many others, but for a quick start, these two attributes would be enough.