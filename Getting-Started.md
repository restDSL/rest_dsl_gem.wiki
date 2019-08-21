Create a service class
```ruby
# some_dir/postman_echo.rb
class PostmanEcho < RestDSL::ServiceBase
  self.service_name = '' # Postman echo has no service name in its url

  rest_call(:get, :echo, 'get')
  rest_call(:post, :echo, 'post')
  rest_call(:get, :auth, 'basic-auth')
end
```
and an associated yaml file
Note: Uses symbolized keys
```yml
# some_dir/postman_echo.yml
:postman_echo_prod: # The name of my environment
  :credentials:
    :user: 'some_user_name'
    :password: 'some_password'
  :headers:
    :some_header: 'foo' 
```

Make calls to your hearts content
```ruby
PostmanEcho.environment = :postman_echo_prod
PostmanEcho.get_echo(params: {word: 'cow'})
```

All services are defined as singletons, if you truly need more than one instance for any reason, 
you can always just dup it into a new constant.  See the specs for more advanced use until I get a chance to write up
more documentation.