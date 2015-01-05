## Pull Requests

To get all (paginated) pull requests for groupbuddies, use the
`pull_requests` operation:

```ruby
Headquarters::Github.pull_requests
```

You can filter these results using anything that github takes in the `q`
parameters of its [search API](https://developer.github.com/v3/search/). For
instance, if you want to get only the open pull requests, you might do:

```ruby
Headquarters::Github.pull_requests(query: 'is:open')
```