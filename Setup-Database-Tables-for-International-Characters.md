To prevent special characters like `ô` from turning into `Ã´`, specify the database settings within the migration file like so:

```ruby
class CreateCharacters < ActiveRecord::Migration
  def change
    create_table :characters, options: "DEFAULT CHARSET=utf8 COLLATE=utf8_bin ENGINE=InnoDB" do |t|
      t.integer   :achievement_points
      t.integer   :gender
      t.integer   :level
      t.string    :portrait
      t.string    :name
      t.integer   :rank

      t.timestamps
    end
  end
end
```