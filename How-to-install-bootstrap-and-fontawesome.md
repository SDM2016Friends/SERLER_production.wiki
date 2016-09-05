### Install
In Gemfile

    gem 'bootstrap-sass', '~> 3.3.6'
    gem 'sass-rails', '~> 5.0'
    gem "font-awesome-rails"

Add `//= require bootstrap-sprockets` in app/assets/javascripts/application.js

    //= require jquery
    //= require jquery_ujs
    //= require turbolinks
    //= require bootstrap-sprockets
    //= require_tree .

Change filename, app/assets/stylesheets/application.css → app/assets/stylesheets/application.css.scss, and add `@import` in application.css.scss

     @import "bootstrap-sprockets";
     @import "bootstrap";
     @import "font-awesome"; 

###Refereces
* [bootstrap-rails](https://github.com/twbs/bootstrap-sass)
* [Bootstrap](http://getbootstrap.com/)
* [font-awesome-rails](https://github.com/bokmann/font-awesome-rails)
* [Fontawesome](http://fontawesome.io/)


