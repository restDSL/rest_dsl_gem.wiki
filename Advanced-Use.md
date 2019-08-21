## RestClient

Internally RestDSL utilizes the rest client gem to make its rest calls and will forward all arguments to it, so if you've created a rest call, any arguments that are available in rest-client will be available on that call.  This means you can do things like

```ruby
PostManEcho.get_echo(verify_ssl: false)
```

For more information check out the [documentation](https://rubydoc.info/github/rest-client/rest-client) for RestClient.

