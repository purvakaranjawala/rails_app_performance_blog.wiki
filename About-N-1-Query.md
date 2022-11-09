N+1 query problem occurs when a query is executed on each result of the previous query, in other words, when an application gets data from the database and then loop through the result of that data.
`# app/models/comment.rb
class Comment < ApplicationRecord
  belongs_to :recipe
end`

`# app/models/recipe.rb
class Recipe < ApplicationRecord
  has_many :comments
end
`

