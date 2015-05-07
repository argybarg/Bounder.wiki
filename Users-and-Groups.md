### In a nutshell
Every resource has a single user (owner) and a single group.

Every user belongs to one or more groups.

To determine if the request.user is 'owner', 'group' or 'world' per resource, we reason among the user/group of the request.user and the resource. Then we read the permissions dictionary, narrowed to that user_type and away we go.

Figuring "owner" and "world" is easy. If the user in the request is the same as the owner of the resource, move on. "World" = none of the above.

Groups, however, are more complex.

### How groups are defined.

We use a model called NestedGroup. That's because every NestedGroup can have a parent (or none). This lets us create 0 or more trees of groups. We can create a forest of disjoint trees if we like.

Consider a very simple model:

![Group Tree](http://i.imgur.com/ibweQus.png)

Let's say we give this user two memberships: 'visd-staff' and 'fsd-guest' ('fsd' stands for Fictional School Disctrict). In plain terms, this is an editor at VISD who also gets to see some of what's going on at FSD. Here is this user's role for two different resources:

![Group Tree and resources](http://i.imgur.com/bz9keSZ.png)

In words: If you own a membership that is an ancestor of the resource's group, you get to use the credentials of your membership on that resource.

Let's look at that idea as zones:

![Membership zones](http://i.imgur.com/NyIlahS.png)

Because these are in one family tree, we assign only one group within the tree to each User. However, the group's manager knows that a member of visd-admin also has 'group' permissions for a resource belonging to visd-staff, visd-user and visd-guest.  A member of visd-user has 'group' permissions for visd-user and visd-guest. But a user that is a member of visd-guest has 'guest' permissions for any resource from the three other groups.

Of course, each group can have an indefinite number of children. We need to test that the NestedGroup manager can return all the children of a given group (without bogging down in recursion).

### Why nested groups?
For one reason, members of one group can create resources in their group, and members of child groups cannot see them (or can see only a little bit about them). So, for instance, visd-staff can create a Challenge, preview it, work on it and then, when satisfied, change its group to visd-user so logged-in users can see it and use it.

For another, we can give extra privileges to certain groups. This lets us have admin, staff and users, and any level of shades in between. We use special configs to grant extra privileges to specific groups -- without necessarily having them as superusers.

This is important because part of our audience is going to be tech types, who will create Challenges and Skillsets and other basic elements; approve Entries and post new Resources, and so on. But we don't want to have to make such users go through the admin site or give them superuser priveleges. We may even want to give members of certain groups the ability to make new resources *within their own groups*, but not within others.

So there's a lot of figuring and abstraction here, but there's also a lot of potential power in a compact space.

Because the permissions are so fine-grained, we can create new abilities by using restricted versions of basic methods. For instance, a staff member may be able to edit a resource entirely, because the "PUT" method is allowed for staff and a staff member has 'write' permissions over many fields. But perhaps a logged-in user can POST a rating on a resource (by clicking on stars), which quietly PUTs the resource with a new compound rating. More on this later. 

### Circular logic
If *everything* has a user and a group, what about users and groups? The answer has to be yes.

First of all, terminology. Users have memberships in groups; that's the basis of our security system. But that's a different questions, and it's why 'memberships' is a separate entity in our resource schema (although not a separate database table). So we can look up:

    user/joeteacher/memberships

and take a look at the life and times of "VISD Users." Maybe some day we'll give them lots of activity and detail. For now, though, they're just security classes and so unlikely to excite us.

In the meantime, though, the *entity* joeteacher also has a group. It's almost certainly 'admin'. Admins alone have the right to post new teachers and delete them. Users should have the right to update some of their information. But only members of the admin group have the right to do things like add memberships or change passwords and so on.

So I sneaked it in there: Users have owners as well. It is...self. We could make some great superuser the owner of all the users in the system, but then users wouldn't be able to edit their own personal information.

Groups are also owned. In this case, they're owned by the superuser, who should be defined in the settings. And do groups belong to groups? Yes: Themselves.

One bug in this: The ORM. At some point, all our procedures are going to, by algorithm, look up the 'user' on the CustomUser's table and not find it there. So there's going to be a self-reference clause, one which says: "If the field you're looking up is the same as the unverbose name of the resource, look it up on the model properties." 