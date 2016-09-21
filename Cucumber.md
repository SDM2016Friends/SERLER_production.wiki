### How to run cucumber
```
rake cucumber
```

###  Cucumber working directory
```
features
```

[Install on Rails](https://cucumber.io/docs/reference/rails)

[Cucumber Reference](https://cucumber.io/docs/reference)



If there is error , generate cucumber 
```
rails g
Could not find bcrypt-3.1.7 in any of the sources
Run `bundle install` to install missing gems.
```

try to this ,kill every spring
```
$ ps aux | grep spring
jason     8361  0.0  0.2 426464 21380 ?        Sl   Apr22   0:01 spring server | wholesale | started 22 hours ago                                                                
jason    11730  1.0  0.2 225632 22276 ?        Ssl  11:46   0:00 spring app    | wholesale | started 55 secs ago | development mode

$ kill 8361
```