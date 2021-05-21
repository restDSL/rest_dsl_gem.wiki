Out of box, RestDSL supports multiple environments, though the default configuration does not.  A pattern like
```ruby
environment = ENV['TEST_ENV'].downcase
RestDSL.config_file_location = "./config/#{environment}"
```

With the following directory structure in your project allows for this.  
```
|\config
| |\ dev
| | | rest_dsl.yaml
| |\ test
| | | rest_dsl.yaml
```

Originally discussed in https://github.com/restDSL/rest_dsl_gem/issues/5