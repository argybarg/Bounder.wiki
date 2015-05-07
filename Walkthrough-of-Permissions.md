### Summary

1. Every resource has one user (owner) and one group. This includes Users and Groups (Users own themselves and Groups' groups are themselves).
2. Groups have parent groups. Thus the entire structure forms 1 or more b-tree structures. This means that we can find all the children of a group, or determine which of two related groups have higher status.
3. Users can be members of multiple groups, although not more than one in the same tree.
4. When a user requests a resource, the backend determines whether the user is 'owner', 'group', or 'world' for this resource. ([This should sound familiar.](http://www.dartmouth.edu/~rc/help/faq/permissions.html))
**For more on 1-4, see [The User-Group Model](The-user-group-model).**
5. There's a master configuration dictionary that records what, precisely, user/group/world is entitled to read/write/execute on this resource. These permissions are set on the resource's fields (model fields and properties) and methods ('GET','PUT','DELETE', along with custom methods such as 'UPVOTE' or 'FLAG', which decompose into combinations of 'GET','PUT','POST' or 'DELETE').
6. The permissions also determine, via the execute bit, what actions the user can take from this resource. 
7. Therefore, in a highly compact way, these octal bits determine a) what the user can see for this resource; and b) What actions the user can perform from here (including going to another resource).
**See [Permissions Codes](Permissions-codes) for the above.**

We have two more ways of conditioning the representation the user gets of a resource.

1. If permissions say a user can GET a set of resources [B,C,D] related to resource [A], the engine goes ahead and GETS resources [B,C,D] and stuffs them into the dictionary under 'related'. And if each of those have related resources the user can GET, it goes ahead and GETs those into their dictionaries under 'related' -- and so on. But two problems: Uncontrolled recursion will get us the entire tree available to the user; and the user doesn't want to see related resources with as much detail as the resource they asked for. They might just want to see B's title and not its long description and all _its_ further related resources. To deal with both problems, we keep a counter on the depth of the recursion and stop when it runs out. We also use the counter and a dictionary to GET progressively lesser representations as we go.
2. Certain groups get more privileges than others. We can create a "staff" group, for instance, and give people belonging to it the right to edit and delete and post bunches of stuff. Then, when the user belonging to the "staff" group qualifies as 'group' for a resource, we substitute the privileges of the 'staff' group. (It's actually more complex than that; see [figuring group privileges](figuring-group-privileges).)

End result:

The entire job of the backend is to generate dictionaries which _completely encapsulate_ what a user may see and where a user may go -- a completely RESTful representation of a resource, right down to the infamous [HATEOAS](http://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven). _There should be nothing more for the template to work out or retrieve_.

The end result, at the client side, is that the user sees **only** what it is allowed to see, and **only** the actions it is allowed to perform. (Of course, we also use security checks to keep the user from seeing or using anything else.)