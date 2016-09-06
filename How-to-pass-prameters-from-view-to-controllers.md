### form_for

```
***.html.erb(view)
<%= form_for(:paper, url: {action: "show"})  do |f| %>
    <%= f.text_field :search_txt %>
    <%= f.select :limit, options_for_select([ "Title", "Author" ], "Title") %>
    <%= f.submit "Search" %>
<% end %>


Parameters: {"utf8"=>"✓", "authenticity_token"=>"Kj3mILV5Hb2juKAja1Tmr5Mbg9WzHA+QQD/J2+mxAtbDGTy76kfpqt47uR1W2nVUIpZGfF0KSjdk59Ge4oF4eQ==", "paper"=>{"search_txt"=>"faaasdf", "limit"=>"Title"}, "commit"=>"Search"}

***.rb (controller)
params[:paper][:search_txt]
params[:paper][:limit]
```
