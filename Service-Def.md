You can define a service like so:

```ruby
require 'rest_dsl/service_base'

class PostManEcho < RestDSL::ServiceBase
  self.service_name = '' # Postman echo has no service name in its url

  rest_call(:get, :echo, 'get')
  rest_call(:post, :echo, 'post')
  rest_call(:get, :auth, 'basic-auth')
  rest_call(:get, :path_params, 'get/:person/:id')
end
```

The first argument is the "Rest Method" that is used to make the call, (:get, :post, :put, :delete, :head, etc etc), the second argument is the name that you wish to refer to the endpoint by in your code. Local Method names are generated on the class based on these two arguments. for example the first rest_call method would generate a method called `PostManEcho.get_echo()`.

The final argument is the url schema for the endpoint.  it supports parameters in the path, defined using symbol substitution.

When you're actually calling your new method, there are a few keyword arguments available that you can leverage.

```ruby
PostManEcho.post_echo(headers: {}, payload: {}, params: {}, url_args: {}, form_data: {}, text: '')
```
```
* headers: a hash of header key value pairs.
* payload: a hash that will be converted to json when sent (default behavior)
* params: an ordered hash of parameters key value pairs that will be appended to the end of your url
    ex: {foo: 'bar', baz: 'blutz'} will become service_url?foo=bar&baz=blutz
* url_args: a hash of arguments to substitute in the url_schema
    ex: PostManEcho.get_url_params(url_args: {person: 'Robert', id: 1}) 
* form_data: a hash that will be passed as raw form data
* text: a string that you wish to pass to the service.
```