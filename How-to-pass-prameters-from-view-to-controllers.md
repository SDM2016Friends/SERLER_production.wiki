### form_for

```
***.html.erb(view)
<%= form_for(:paper, url: {action: "show"})  do |f| %>
    <%= f.text_field :search_txt %>
    <%= f.select :limit, options_for_select([ "Title", "Author" ], "Title") %>
    <%= f.submit "Search" %>
<% end %>


***.rb (controller)
params[:paper][:search_txt]
params[:paper][:limit]
```
