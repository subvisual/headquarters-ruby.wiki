Out of the box, `headquarters` will log all requests and responses to `STDOUT`, you can use any logger you want, though:

```ruby
Headquarters.logger = Logger.new(STDERR)
```