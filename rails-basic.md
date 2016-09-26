### How to run rails on Cloud 9
```
rails server -b 0.0.0.0 -p 8080
```

### Address of Cloud 9 in Browser
http://workspacename.username.c9users.io
```
https://sw_agile.chandleryang1.c9users.io/
```

### Show all route path
```
rake routes
```
### Insert data into Database
```
rake db:seed RAILS_ENV=production
```
### form_for

```
***.html.erb(view)
<%= form_for(:paper, url: {action: "show"})  do |f| %>
    <%= f.text_field :search_txt %>
    <%= f.select :field, options_for_select([["Title", "title" ], ["Author", "authors"]],"Title") %>
    <%= f.submit "Search" %>
<% end %>


***.rb (controller)
params[:paper][:search_txt]
params[:paper][:field]
```
