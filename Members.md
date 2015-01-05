To retrieve a collection of all members of the team you might use the `all` operation:

```ruby
Headquarters::Member.all
```

Or you can search for a specific email

```ruby
Headquarters::Member.search('mpalhas@groupbuddies.com')
```

## Internal

With basic authentication support, you may use the `all_internal` operation. This will return the same list of users, with additional information for each one:

```ruby
Headquarters::Member.all_internal
```