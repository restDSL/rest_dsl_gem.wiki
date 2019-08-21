### FromFile

FromFile adds a dsl helper to classes that you extend it on.  It abstracts loading information from yaml files or json files to read a bit better than if you were calling JSON.parse or Psych.load_file

To use it on rspec you'd call
```ruby
config.extend RestDSL::DSLExtensions::FromFile
```
in your spec-helper, and to use it in cucumber you'd call
```ruby
World RestDSL::DSLExtensions::FromFile
```

It can then be used like
```ruby
PostManEcho.post_echo(payload: from_file("#{__dir__}/requests/my_shiny_request.json"))
```