``` ruby
class CreateUsers < ActiveRecord::Migration
  def change
    create_table :users do |t|
      t.string :login
      t.string :username

      t.integer :role_id # require!!!

      t.timestamps
    end
  end
end
```