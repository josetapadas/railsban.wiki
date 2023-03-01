We can now change our index view to have a styled kanban board.

The main application css can be extended at _app/assets/stylesheets/application.css_:

```
.boards-container {
    display: grid;
    grid-auto-columns: 272px;
    grid-auto-flow: column;
    grid-gap: 8px;
    height: 100vh;
    overflow: auto;
}

.boards-container__board {
    background: #EBECF0;
    border-radius: 3px;
    display: grid;
    grid-auto-rows: max-content;
    grid-gap: 10px;
    padding: 10px;
}

.boards-container__board h1 {
    font-size: 16px;
    margin: 0 0 12px 0;
}

.boards-container__board__card {
    background: #FFF;
    box-shadow: 0 1px 0 rgba(9, 30, 66, .25);
    border-radius: 3px;
    padding: 10px;
}
```

And we can change our main view to loop on it at _app/views/home/index.html.erb_ :

```
<h1>Railsban</h1>
<p>Welcome to our Kanban board on Rails!</p>
<p><%= link_to "add a new card", new_card_path %></p>

<div>
    <div class="boards-container">
        <% @states.each do |state| %>
            <div class="boards-container__board">
                <h1><%= state.name %></h1>
                <% state.cards.each do |card| %>
                    <div class="boards-container__board__card">
                        <%= link_to(card) do %><%= card.name %><% end %>
                    </div>
                <% end %>
            </div>
        <% end %>
        </div>
    </div>
</div>
```

To be able to use the above `@statuses` variable we must then instantiate it on our controller at _app/controllers/home_controller.rb_: 

```
class HomeController < ApplicationController
    def index
        @states = State.all
    end
end
```

After this we can see now our application main layout:

<img width="1624" alt="image" src="https://user-images.githubusercontent.com/2318265/222018367-e78ddac8-f211-4075-8204-7553baa47482.png">
