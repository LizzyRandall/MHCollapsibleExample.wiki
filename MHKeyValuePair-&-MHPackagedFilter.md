MHKeyValuePair class was created because NSDictionary does not allow for duplicate keys. A filter could have the same parent with multiple selections.
Example:
Surveys have survey questions, each of these questions could have multiple answers. So a question could be: How long have you been in America?

The user could have selected 6 months and 2+ years. The question "How long have you been in America?" would then be these pairs:
How long have you been in America? 6 months
How long have you been in America? 2+ years

The question could not be a key in a dictionary since it would be the same, but as far as a filter goes it is valid to pick more than one answer per question.

This is why the simple KeyValue pair class was created. It's surprising apple does not have a NSPair kind of class because a dictionary is not only overkill for one key value pair but it doesn't allow for flexibility of grouping keys of the same label.

MHPackagedFilter is a subclass of MHKeyValuePair with an array of MHKeyValuePairs (follow that logic!). It is a hierarchy MHKeyValuePair with its own key value but also array of key value pairs.

Example:
MHPackageFilter key: survey value: questions
Sub key/values:
How long have you been in America? 6 months - 1 key/value pair
How long have you been in America 2+ years - 1 key/value pair
..and so forth

The filter contains wrapper methods to create key/value pair and add it to its array along with returning keys at indexes or values at indexes.

`
- (void)addFilterWithKey:(NSString*)key value:(NSString*)value;

- (NSString*)returnValueAtIndex:(NSUInteger)index;

- (NSString*)returnKeyAtIndex:(NSUInteger)index;
`