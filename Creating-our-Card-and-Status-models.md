## 1) Creating our Card model, view and controller

So, as we are creating a new model called `Card` we will use one rails tool named `scaffold` that will create for us, in the midst of other tools, a corresponding controller and views:

```
rails generate scaffold Card name:string description:text
```

When we restart our server we will see an error. This means we still have to run a new concept called "migration". Running this migration will create the table on our database.

We are then ready to boot our application and we can see on a new route at http://localhost:3000/cards/ gets created and we can then actually have a out of the box CRUD for our new model:

<img width="1624" alt="image" src="https://user-images.githubusercontent.com/2318265/222014527-12a17c69-a160-4db2-ae2d-abd81646f9fe.png">

## 3) Listing the cards on our homepage

We can then use the `Embedded Ruby` templating language to create a list of our cards in our Home index view:

```
<div>
    <h2>Temporary cards list:</h2>
    <ul>
    <% @cards.each do |card| %>
        <li><%= link_to(card) do %><%= card.name %><% end %>
    <% end %>
</div>
```

## 3) Adding a relation to a Status model

Now that we have cards, we may want to separate our cards by status, for this we will create a new model:

```
rails generate scaffold Status name:string
```

And we get as well a CRUD for our statuses if we access http://localhost:3000/statuses we get the same forms for this new model.

Now we need to hook the relation between the two models, meaning:

- Our Card model at _app/models/card.rb_ needs to belong to a `Status`:

```
class Card < ApplicationRecord
    belongs_to :status
end
```

- Our Status model, at _app/models/status.rb_ can have many Cards associated with it:

```
class State < ApplicationRecord
    has_many :cards
end
```

This of course is just the object representation so we would need to create a migration to alter the database schema:

```
rails generate migration AddCardsToStatus
```

And we can instruct on this migration code at _db/migrate/(timestamp)_add_cards_to_status.rb_ that we are adding the foreign key to the Cards table:

```
class AddCardsToStatus < ActiveRecord::Migration[7.0]
  def change
    add_column :cards, :state_id, :integer
    add_index :cards, :state_id
  end
end
```

By running the migration we can get the change on the database:

```
rails db:migrate
```

Now we can alter our form so we can adapt the relation on the CRUD. We need to first access the view at _app/views/cards/_form.html.erb_, and add a helper that generates a dropdown:

```
  <div>
    <%= form.label :state, style: "display: block" %>
    <%= form.collection_select :status_id, Status.all, :id, :name %>
  </div>
```

In order to allow this new `status_id` parameter to be handled by the controller, we must let it know that this is one whitelisted parameter for any action by going to the cards controller at _app/controllers/cards_controller.rb_ and at the bottom change the following method to include the `status_id` parameter:

```
# Only allow a list of trusted parameters through.
def card_params
  params.require(:card).permit(:name, :description, :status_id)
end
```

Now we have our relation set up and the dropdown to alter the status for a card:

<img width="1624" alt="image" src="https://user-images.githubusercontent.com/2318265/222017098-f697a6ed-57ea-48ad-afa3-49782f498a8e.png">


