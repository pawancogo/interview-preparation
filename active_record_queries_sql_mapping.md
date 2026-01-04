# Active Record Queries to SQL Mapping

This guide provides a comprehensive mapping of Active Record query methods to their corresponding SQL queries. Understanding this mapping helps you write efficient queries and debug performance issues.

## Setup for Examples

```ruby
# Models used in examples
class User < ApplicationRecord
  has_many :posts
  has_many :comments
end

class Post < ApplicationRecord
  belongs_to :user
  has_many :comments
  has_and_belongs_to_many :tags
end

class Comment < ApplicationRecord
  belongs_to :user
  belongs_to :post
end
```

## Basic CRUD Operations

### Create

```ruby
# INSERT INTO users (name, email, created_at, updated_at) VALUES ('John', 'john@example.com', NOW(), NOW())
User.create(name: 'John', email: 'john@example.com')

# INSERT INTO users (name, email, created_at, updated_at) VALUES ('John', 'john@example.com', NOW(), NOW())
user = User.new(name: 'John', email: 'john@example.com')
user.save
```

### Read (Find)

```ruby
# SELECT * FROM users WHERE id = 1 LIMIT 1
User.find(1)

# SELECT * FROM users WHERE id IN (1, 2, 3)
User.find([1, 2, 3])

# SELECT * FROM users WHERE id = 1 LIMIT 1
User.find_by(id: 1)

# SELECT * FROM users WHERE name = 'John' LIMIT 1
User.find_by(name: 'John')

# SELECT * FROM users WHERE name = 'John' AND email = 'john@example.com' LIMIT 1
User.find_by(name: 'John', email: 'john@example.com')

# SELECT * FROM users ORDER BY id ASC LIMIT 1
User.first

# SELECT * FROM users ORDER BY id DESC LIMIT 1
User.last

# SELECT * FROM users
User.all
```

### Update

```ruby
# UPDATE users SET name = 'Jane', updated_at = NOW() WHERE id = 1
user = User.find(1)
user.update(name: 'Jane')

# UPDATE users SET name = 'Jane', email = 'jane@example.com', updated_at = NOW() WHERE id = 1
user.update(name: 'Jane', email: 'jane@example.com')

# UPDATE users SET name = 'Anonymous', updated_at = NOW()
User.update_all(name: 'Anonymous')

# UPDATE users SET last_login = NOW(), updated_at = NOW() WHERE active = true
User.where(active: true).update_all(last_login: Time.now)
```

### Delete

```ruby
# DELETE FROM users WHERE id = 1
user = User.find(1)
user.delete

# DELETE FROM users WHERE id = 1 (runs callbacks)
user.destroy

# DELETE FROM users WHERE id IN (1, 2, 3)
User.delete([1, 2, 3])

# DELETE FROM users WHERE id IN (1, 2, 3) (runs callbacks)
User.destroy([1, 2, 3])

# DELETE FROM users
User.delete_all

# DELETE FROM users (runs callbacks)
User.destroy_all

# DELETE FROM users WHERE created_at < '2023-01-01'
User.where('created_at < ?', Date.new(2023, 1, 1)).delete_all
```

## WHERE Conditions

### Simple Conditions

```ruby
# SELECT * FROM users WHERE name = 'John'
User.where(name: 'John')

# SELECT * FROM users WHERE age = 25
User.where(age: 25)

# SELECT * FROM users WHERE active = true
User.where(active: true)

# SELECT * FROM users WHERE age > 18
User.where('age > ?', 18)

# SELECT * FROM users WHERE name LIKE 'J%'
User.where('name LIKE ?', 'J%')

# SELECT * FROM users WHERE age BETWEEN 18 AND 65
User.where(age: 18..65)

# SELECT * FROM users WHERE name IN ('John', 'Jane', 'Bob')
User.where(name: ['John', 'Jane', 'Bob'])

# SELECT * FROM users WHERE id IN (1, 2, 3, 4, 5)
User.where(id: [1, 2, 3, 4, 5])
```

### Multiple Conditions

```ruby
# SELECT * FROM users WHERE name = 'John' AND age = 25
User.where(name: 'John', age: 25)

# SELECT * FROM users WHERE name = 'John' AND age > 18
User.where(name: 'John').where('age > ?', 18)

# SELECT * FROM users WHERE (name = 'John' OR name = 'Jane') AND age > 18
User.where(name: ['John', 'Jane']).where('age > ?', 18)
```

### NOT Conditions

```ruby
# SELECT * FROM users WHERE NOT (name = 'John')
User.where.not(name: 'John')

# SELECT * FROM users WHERE age NOT IN (18, 19, 20)
User.where.not(age: [18, 19, 20])

# SELECT * FROM users WHERE NOT (age > 18)
User.where('age <= ?', 18)
```

## Ordering

```ruby
# SELECT * FROM users ORDER BY created_at DESC
User.order(created_at: :desc)

# SELECT * FROM users ORDER BY name ASC
User.order(:name)

# SELECT * FROM users ORDER BY name ASC, created_at DESC
User.order(name: :asc, created_at: :desc)

# SELECT * FROM users ORDER BY name ASC, created_at DESC
User.order('name ASC, created_at DESC')
```

## Limiting and Pagination

```ruby
# SELECT * FROM users LIMIT 10
User.limit(10)

# SELECT * FROM users LIMIT 10 OFFSET 20
User.limit(10).offset(20)

# SELECT * FROM users LIMIT 10 OFFSET 0 (Rails 7+)
User.first(10)

# SELECT * FROM users LIMIT 1 OFFSET 9 (Rails 7+)
User.second(10)  # 10th record
```

## Grouping and Aggregation

```ruby
# SELECT status, COUNT(*) FROM users GROUP BY status
User.group(:status).count

# SELECT status, AVG(age) FROM users GROUP BY status
User.group(:status).average(:age)

# SELECT status, SUM(salary) FROM users GROUP BY status
User.group(:status).sum(:salary)

# SELECT status, COUNT(*) FROM users GROUP BY status HAVING COUNT(*) > 5
User.group(:status).having('COUNT(*) > 5').count

# SELECT DATE(created_at), COUNT(*) FROM users GROUP BY DATE(created_at)
User.group("DATE(created_at)").count
```

## Joins

### Inner Join

```ruby
# SELECT users.* FROM users INNER JOIN posts ON posts.user_id = users.id
User.joins(:posts)

# SELECT users.*, posts.title FROM users INNER JOIN posts ON posts.user_id = users.id
User.joins(:posts).select('users.*, posts.title')

# SELECT users.* FROM users INNER JOIN posts ON posts.user_id = users.id INNER JOIN comments ON comments.post_id = posts.id
User.joins(posts: :comments)
```

### Left Join

```ruby
# SELECT users.* FROM users LEFT OUTER JOIN posts ON posts.user_id = users.id
User.left_joins(:posts)

# SELECT users.* FROM users LEFT OUTER JOIN posts ON posts.user_id = users.id LEFT OUTER JOIN comments ON comments.post_id = posts.id
User.left_joins(posts: :comments)
```

### Custom Joins

```ruby
# SELECT users.* FROM users INNER JOIN posts ON posts.user_id = users.id AND posts.published = true
User.joins("INNER JOIN posts ON posts.user_id = users.id AND posts.published = true")

# SELECT users.* FROM users LEFT JOIN profiles ON profiles.user_id = users.id
User.joins("LEFT JOIN profiles ON profiles.user_id = users.id")
```

## Includes (Eager Loading)

```ruby
# SELECT * FROM users WHERE id IN (1,2,3)
# SELECT * FROM posts WHERE user_id IN (1,2,3)
User.includes(:posts).where(id: [1, 2, 3])

# SELECT * FROM users WHERE id IN (1,2,3)
# SELECT * FROM posts WHERE user_id IN (1,2,3)
# SELECT * FROM comments WHERE post_id IN (SELECT id FROM posts WHERE user_id IN (1,2,3))
User.includes(posts: :comments).where(id: [1, 2, 3])

# SELECT * FROM users WHERE id IN (1,2,3)
# SELECT * FROM posts WHERE user_id IN (1,2,3)
# SELECT * FROM profiles WHERE user_id IN (1,2,3)
User.includes(:posts, :profile).where(id: [1, 2, 3])
```

## Pluck and Select

```ruby
# SELECT name FROM users
User.pluck(:name)

# SELECT id, name FROM users
User.pluck(:id, :name)

# SELECT DISTINCT name FROM users
User.distinct.pluck(:name)

# SELECT name, email FROM users WHERE active = true
User.where(active: true).pluck(:name, :email)

# SELECT * FROM users
User.select('*')

# SELECT id, name FROM users
User.select(:id, :name)

# SELECT id, name, LENGTH(name) as name_length FROM users
User.select(:id, :name, 'LENGTH(name) as name_length')
```

## Existence and Count

```ruby
# SELECT 1 FROM users WHERE email = 'john@example.com' LIMIT 1
User.exists?(email: 'john@example.com')

# SELECT 1 FROM users WHERE id = 1 LIMIT 1
User.exists?(1)

# SELECT COUNT(*) FROM users
User.count

# SELECT COUNT(*) FROM users WHERE active = true
User.where(active: true).count

# SELECT COUNT(DISTINCT name) FROM users
User.distinct.count(:name)
```

## Distinct

```ruby
# SELECT DISTINCT * FROM users
User.distinct

# SELECT DISTINCT name FROM users
User.distinct.pluck(:name)

# SELECT DISTINCT name, email FROM users
User.distinct.pluck(:name, :email)
```

## Calculations

```ruby
# SELECT COUNT(*) FROM users
User.count

# SELECT COUNT(*) FROM users WHERE active = true
User.where(active: true).count

# SELECT SUM(salary) FROM users
User.sum(:salary)

# SELECT AVG(age) FROM users
User.average(:age)

# SELECT MIN(created_at) FROM users
User.minimum(:created_at)

# SELECT MAX(updated_at) FROM users
User.maximum(:updated_at)
```

## Subqueries

```ruby
# SELECT * FROM posts WHERE user_id IN (SELECT id FROM users WHERE active = true)
active_user_ids = User.where(active: true).select(:id)
Post.where(user_id: active_user_ids)

# SELECT * FROM users WHERE id IN (SELECT DISTINCT user_id FROM posts)
users_with_posts = Post.distinct.pluck(:user_id)
User.where(id: users_with_posts)
```

## Raw SQL Queries

```ruby
# Execute raw SQL (returns result)
ActiveRecord::Base.connection.execute("SELECT * FROM users")

# Find by raw SQL
User.find_by_sql("SELECT * FROM users WHERE active = true")

# Execute query and return result set
result = ActiveRecord::Base.connection.exec_query("SELECT COUNT(*) as count FROM users")
result.first['count']

# Execute query with parameters
ActiveRecord::Base.connection.exec_query("SELECT * FROM users WHERE name = $1", "sql", [params[:name]])
```

## Transactions

```ruby
# BEGIN
# UPDATE accounts SET balance = balance - 100 WHERE id = 1
# UPDATE accounts SET balance = balance + 100 WHERE id = 2
# COMMIT
ActiveRecord::Base.transaction do
  account1 = Account.find(1)
  account2 = Account.find(2)
  account1.update!(balance: account1.balance - 100)
  account2.update!(balance: account2.balance + 100)
end
```

## Locking

### Optimistic Locking

```ruby
# SELECT * FROM posts WHERE id = 1
# UPDATE posts SET title = 'New Title', lock_version = 2 WHERE id = 1 AND lock_version = 1
post = Post.find(1)
post.update(title: 'New Title')
```

### Pessimistic Locking

```ruby
# BEGIN
# SELECT * FROM posts WHERE id = 1 FOR UPDATE
# UPDATE posts SET title = 'New Title' WHERE id = 1
# COMMIT
Post.transaction do
  post = Post.lock.find(1)
  post.update(title: 'New Title')
end

# SELECT * FROM posts WHERE id = 1 FOR UPDATE SKIP LOCKED
Post.lock('FOR UPDATE SKIP LOCKED').find(1)
```

## Scopes

```ruby
class User < ApplicationRecord
  scope :active, -> { where(active: true) }
  scope :recent, -> { where('created_at > ?', 1.week.ago) }
  scope :by_name, ->(name) { where('name LIKE ?', "%#{name}%") }
end

# SELECT * FROM users WHERE active = true
User.active

# SELECT * FROM users WHERE active = true AND created_at > '2023-12-29'
User.active.recent

# SELECT * FROM users WHERE active = true AND name LIKE '%John%'
User.active.by_name('John')
```

## Association Queries

```ruby
# SELECT * FROM posts WHERE user_id = 1
user = User.find(1)
user.posts

# SELECT * FROM posts WHERE user_id = 1 AND published = true
user.posts.where(published: true)

# SELECT COUNT(*) FROM posts WHERE user_id = 1
user.posts.count

# SELECT * FROM users WHERE id IN (SELECT user_id FROM posts WHERE published = true)
User.joins(:posts).where(posts: { published: true }).distinct

# SELECT users.*, COUNT(posts.id) as posts_count FROM users LEFT JOIN posts ON posts.user_id = users.id GROUP BY users.id
User.left_joins(:posts).group('users.id').select('users.*, COUNT(posts.id) as posts_count')
```

## Complex Queries with Arel

```ruby
users = User.arel_table
posts = Post.arel_table

# SELECT * FROM users WHERE age > 18 AND (name LIKE 'J%' OR email LIKE '%@example.com')
query = users.where(users[:age].gt(18)).where(
  users[:name].matches('J%').or(users[:email].matches('%@example.com'))
)
User.where(query)

# Subquery with Arel
# SELECT * FROM users WHERE id IN (SELECT user_id FROM posts WHERE created_at > '2023-01-01')
recent_posts = posts.where(posts[:created_at].gt(Date.new(2023, 1, 1))).project(:user_id)
User.where(users[:id].in(recent_posts))
```

## Query with Ranges and Arrays

```ruby
# SELECT * FROM users WHERE age BETWEEN 18 AND 65
User.where(age: 18..65)

# SELECT * FROM users WHERE age >= 18
User.where(age: 18..)

# SELECT * FROM users WHERE age <= 65
User.where(age: ..65)

# SELECT * FROM users WHERE id IN (1, 2, 3, 4, 5)
User.where(id: [1, 2, 3, 4, 5])

# SELECT * FROM users WHERE name IN ('John', 'Jane', 'Bob')
User.where(name: ['John', 'Jane', 'Bob'])
```

## Date and Time Queries

```ruby
# SELECT * FROM users WHERE created_at > '2023-01-01'
User.where('created_at > ?', Date.new(2023, 1, 1))

# SELECT * FROM users WHERE created_at BETWEEN '2023-01-01' AND '2023-12-31'
User.where(created_at: Date.new(2023, 1, 1)..Date.new(2023, 12, 31))

# SELECT * FROM users WHERE EXTRACT(YEAR FROM created_at) = 2023
User.where('EXTRACT(YEAR FROM created_at) = ?', 2023)

# SELECT * FROM users WHERE created_at >= '2023-01-01 00:00:00' AND created_at < '2024-01-01 00:00:00'
User.where(created_at: Date.new(2023, 1, 1).beginning_of_year..Date.new(2023, 1, 1).end_of_year)
```

## NULL Handling

```ruby
# SELECT * FROM users WHERE name IS NULL
User.where(name: nil)

# SELECT * FROM users WHERE name IS NOT NULL
User.where.not(name: nil)

# SELECT * FROM users WHERE name IS NULL OR name = ''
User.where('name IS NULL OR name = ?', '')
```

## LIKE and Pattern Matching

```ruby
# SELECT * FROM users WHERE name LIKE 'John%'
User.where('name LIKE ?', 'John%')

# SELECT * FROM users WHERE name ILIKE 'john%' (PostgreSQL case-insensitive)
User.where('name ILIKE ?', 'john%')

# SELECT * FROM users WHERE name LIKE '%John%'
User.where('name LIKE ?', '%John%')

# SELECT * FROM users WHERE email LIKE '%@gmail.com'
User.where('email LIKE ?', '%@gmail.com')
```

## UNION Queries

```ruby
# (SELECT id, name, 'user' as type FROM users) UNION (SELECT id, title as name, 'post' as type FROM posts)
user_query = User.select(:id, :name, "'user' as type")
post_query = Post.select(:id, :title, "'post' as type")
User.from("(#{user_query.to_sql} UNION #{post_query.to_sql}) AS results")
```

This comprehensive mapping shows how Active Record methods translate to SQL queries. Understanding these mappings helps you write efficient database queries and optimize performance in Rails applications.