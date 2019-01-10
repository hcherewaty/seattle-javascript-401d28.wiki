In mongoose, you can create subdocs in docs, or said another way, nesting schemas within schemas.

2 distinct notions of subdocuments:  arrays of subdocs and singles nested subdocs./

Example:
`var childSchema = new Schema({ name: 'string' });

var parentSchema = new Schema({
  // Array of subdocuments
  children: [childSchema],
  // Single nested subdocuments. Caveat: single nested subdocs only work
  // in mongoose >= 4.2.0
  child: childSchema
});`


Nest schemas can also have:  middleware, custom validation logic, virtuals, and other features that top-level schemas possess.  Key difference:  subdocs are saved whenever their top-level parent doc is saved, not individually.

Subdocs also have save and validate middleware; so calling save() on parent doc triggers save() on subdoc.

Subdocs have a default _id; ex:  `var doc = parent.children.id(_id);` 



_examples pulled from: https://mongoosejs.com/docs/subdocs.html_