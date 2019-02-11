# Context

Instead of passing data through the component tree by passing down props manually at every level, you can use context instead.
Context is a way to share values between components without explicitly passing props through every level of the tree.  For example, if you had a UI theme that was required by many components, you'd want to use context rather than passing props continuously.

Another way to think of context, is as 'global' data for React tree components.  For instance, a current authenticated user, theme, or preferred language would be data you would want as global information for the appropriate components.

Its primary use is for data that needs to be accessible to many components at various nested levels.  **Note:**  It can make component reuse difficult, so use sparingly.

It basically allows you to 'broadcast' data, and changes to it, to other nested components.  More examples:  UI themes (as already mentioned), data cache, and current location.

