# Ruby on Rails Interview Questions

This document contains interview questions for Ruby on Rails developers, categorized by experience level: Basic, Medium, High, and Advanced.

## Basic Level

1. What is Ruby on Rails? What are its main components?
2. Explain the MVC (Model-View-Controller) architecture in Rails.
3. How do you create a new Rails application?
4. What is the purpose of the `rails new` command?
5. What are migrations in Rails? How do you create and run them?
6. Explain the role of ActiveRecord in Rails.
7. How do you define a model in Rails?
8. What are controllers in Rails? How do you create one?
9. Explain views in Rails. What are ERB templates?
10. How do you start a Rails server?
11. What is the Rails router? How do you define routes?
12. Explain RESTful routes in Rails.
13. How do you create a simple CRUD application in Rails?
14. What are Rails generators? Give examples.
15. How do you install and use Rails?

### Practical Questions

1. Generate a new Rails application and explain the directory structure.
2. Create a model `User` with attributes name and email.
3. Write a migration to add a `created_at` timestamp to a table.
4. Define routes for a blog with posts and comments.
5. Create a controller action to list all posts.
6. Write an ERB view to display a list of items.
7. How do you run Rails console and create a user record?
8. Implement a simple form to create a new post.
9. Write a validation for email format in a model.
10. How do you start the Rails server and access it in a browser?

## Medium Level

1. Explain associations in ActiveRecord (has_many, belongs_to, etc.).
2. How do you validate data in Rails models?
3. What are callbacks in Rails? Give examples.
4. How do you handle forms in Rails? Explain form helpers.
5. What is the asset pipeline in Rails?
6. Explain the use of partials in views.
7. How do you implement authentication in Rails?
8. What are sessions and cookies in Rails?
9. How do you handle file uploads in Rails?
10. Explain the use of `before_action` and `after_action` in controllers.
11. What are Rails concerns? How do they help?
12. How do you work with databases in Rails? (SQLite, PostgreSQL)
13. Explain the N+1 query problem and how to solve it.
14. What are scopes in Rails models?
15. How do you implement pagination in Rails?
16. What is the Rails console? How do you use it?
17. Explain the difference between `render` and `redirect_to`.
18. How do you handle errors in Rails applications?
19. What are Rails engines?
20. How do you deploy a Rails application?

### Practical Questions

1. Write a migration to add an index to a database column.
2. Implement a has_many association between User and Post models.
3. Create a custom validation for a model attribute.
4. Write a callback to set a default value before saving.
5. Implement pagination using Kaminari in a controller.
6. How do you use ActiveRecord to query posts with comments?
7. Write a scope for published posts.
8. Implement file upload using CarrierWave.
9. Create a partial view for displaying a comment.
10. How do you test a model validation using RSpec?

## High Level

1. Explain the Rails request-response cycle.
2. How does Rails handle security? (CSRF, XSS, etc.)
3. What are Rails middlewares? How do they work?
4. Explain the use of `ActiveModel` and `ActiveSupport`.
5. How do you optimize Rails applications for performance?
6. What is caching in Rails? Types of caching.
7. How do you implement background jobs in Rails? (Sidekiq, etc.)
8. Explain the use of `ActionCable` for real-time features.
9. How do you handle internationalization (i18n) in Rails?
10. What are Rails API-only applications?
11. How do you test Rails applications? (RSpec, Minitest)
12. Explain the use of `ActiveJob` for job queuing.
13. How do you implement search functionality in Rails?
14. What are Rails concerns and how to use them effectively?
15. How do you handle database transactions in Rails?
16. Explain the Rails asset compilation process.
17. How do you implement custom validators in Rails?
18. What is the role of `Rack` in Rails?
19. How do you monitor and debug Rails applications?
20. What are the best practices for Rails development?

### Practical Questions

1. Implement caching for a frequently accessed query.
2. Write a custom middleware to log request times.
3. How do you set up ActionCable for a chat feature?
4. Implement background job processing with Sidekiq.
5. Write a test for a controller action using RSpec.
6. Optimize a slow query using includes and joins.
7. Implement authentication with Devise.
8. Create a custom ActiveRecord type.
9. How do you handle internationalization in views?
10. Write a service object for business logic.

## Advanced Level

1. How does Rails' autoloading work? (Zeitwerk)
2. Explain the internals of ActiveRecord query building.
3. How do you implement custom Rails generators?
4. What is the Rails engine architecture? How to build one?
5. How do you handle multi-tenancy in Rails?
6. Explain the use of `ActiveRecord::Relation` and Arel.
7. How do you implement custom middleware in Rails?
8. What are Rails' performance profiling tools?
9. How do you implement microservices with Rails?
10. Explain the Rails 7 features (e.g., Hotwire, import maps).
11. How do you handle database sharding in Rails?
12. What is the role of `Spring` in Rails development?
13. How do you implement custom ActiveRecord types?
14. Explain the use of `ActionController::API`.
15. How do you secure Rails applications at the infrastructure level?
16. What are the advanced features of Rails routing?
17. How do you implement event-driven architecture in Rails?
18. Explain the Rails application templates.
19. How do you contribute to Rails core or plugins?
20. What are the future trends in Rails development?

### Practical Questions

1. Implement a custom Rails generator for a scaffold.
2. Write a Rails engine with a mountable route.
3. How do you build a multi-tenant application?
4. Implement Arel queries for complex database operations.
5. Create a custom middleware for API rate limiting.
6. How do you set up Rails with Kubernetes?
7. Write a script for zero-downtime deployment.
8. Implement database sharding for a model.
9. How do you profile a Rails application with New Relic?
10. Contribute a pull request to Rails core.

## Scalability and Performance

1. How do you handle database scaling in Rails? (Read replicas, sharding)
2. Explain the use of database connection pooling in Rails.
3. How do you implement caching strategies in large Rails apps? (Fragment, page, action caching)
4. What is Russian Doll caching in Rails?
5. How do you optimize ActiveRecord queries for performance?
6. Explain the use of `includes`, `joins`, and `preload` in Rails.
7. How do you handle N+1 queries in complex associations?
8. What are database indexes? How do you add them in Rails?
9. How do you implement pagination efficiently? (Kaminari, will_paginate)
10. Explain the use of `find_each` and `find_in_batches`.
11. How do you optimize asset loading in Rails?
12. What is the role of CDNs in Rails applications?
13. How do you implement load balancing for Rails apps?
14. Explain horizontal vs vertical scaling for Rails.
15. How do you use background jobs to improve performance? (Sidekiq, Resque)
16. What is the difference between synchronous and asynchronous processing?
17. How do you handle long-running tasks in Rails?
18. Explain the use of `ActiveJob` with adapters.
19. How do you monitor application performance? (New Relic, Scout)
20. What are APM tools and how do they help?
21. How do you implement rate limiting in Rails?
22. Explain the use of `Rack::Attack` for security and performance.
23. How do you optimize Rails boot time?
24. What is the `bootsnap` gem and how does it work?
25. How do you handle memory leaks in Rails applications?
26. Explain garbage collection tuning for Rails.
27. How do you implement caching at the database level?
28. What are materialized views and how to use them in Rails?
29. How do you handle database migrations in production?
30. Explain zero-downtime deployments for Rails.

### Practical Questions

1. Implement fragment caching for a partial view.
2. Write a migration for database sharding.
3. Set up read replicas in a Rails app.
4. Optimize a query with database indexes.
5. Implement background job for email sending.
6. How do you use `preload` to avoid N+1 queries?
7. Configure Puma for multiple workers.
8. Implement HTTP caching headers.
9. Profile a slow action with `rack-mini-profiler`.
10. Set up monitoring with Prometheus.

## Security

1. How does Rails protect against CSRF attacks?
2. Explain XSS prevention in Rails.
3. How do you implement authentication in Rails? (Devise, custom)
4. What is OAuth and how to implement it in Rails?
5. How do you handle password security? (bcrypt)
6. Explain the use of `has_secure_password`.
7. How do you implement authorization in Rails? (Pundit, CanCanCan)
8. What are Rails security best practices?
9. How do you handle sensitive data in Rails? (Encryption)
10. Explain the use of `ActiveRecord::Encryption`.
11. How do you prevent SQL injection in Rails?
12. What is mass assignment vulnerability? How to prevent it?
13. How do you secure API endpoints in Rails?
14. Explain JWT authentication in Rails.
15. How do you handle session security?
16. What is the `secure` flag for cookies?
17. How do you implement HTTPS in Rails?
18. Explain the use of `force_ssl` in Rails.
19. How do you handle security headers? (Content Security Policy)
20. What is the `secure_headers` gem?
21. How do you audit security in Rails applications?
22. Explain the use of `brakeman` for security scanning.
23. How do you handle file upload security?
24. What are the risks of user-generated content?
25. How do you implement two-factor authentication in Rails?
26. Explain the use of `devise-two-factor`.
27. How do you handle password reset securely?
28. What is the difference between authentication and authorization?
29. How do you secure background jobs?
30. Explain security considerations for third-party integrations.

### Practical Questions

1. Implement CSRF protection in a form.
2. Write a custom validator for password strength.
3. Set up OAuth authentication with Doorkeeper.
4. Implement JWT token handling.
5. Configure HTTPS and SSL certificates.
6. Use `brakeman` to scan for vulnerabilities.
7. Implement two-factor authentication.
8. Secure API endpoints with authentication.
9. Handle file upload security with validations.
10. Set up Content Security Policy headers.

## Testing

1. How do you set up testing in Rails? (Minitest, RSpec)
2. Explain the difference between unit, integration, and system tests.
3. How do you write model tests in Rails?
4. What are fixtures and factories in Rails testing?
5. Explain the use of `FactoryBot` for test data.
6. How do you test controllers in Rails?
7. What are request specs vs controller specs?
8. How do you test views in Rails?
9. Explain the use of Capybara for integration testing.
10. How do you test JavaScript in Rails? (Selenium, WebDriver)
11. What is the `system` test framework in Rails?
12. How do you mock and stub in Rails tests?
13. Explain the use of `mocha` or `rspec-mocks`.
14. How do you test mailers in Rails?
15. What are test doubles and when to use them?
16. How do you test background jobs?
17. Explain testing with `ActiveJob::TestHelper`.
18. How do you test APIs in Rails?
19. What is the `rails-controller-testing` gem?
20. How do you handle test database setup?
21. Explain the use of `database_cleaner`.
22. How do you run tests in parallel?
23. What is the `parallel_tests` gem?
24. How do you measure test coverage? (SimpleCov)
25. Explain TDD vs BDD in Rails.
26. How do you test performance in Rails?
27. What are benchmark tests?
28. How do you test security features?
29. Explain the use of `rspec-rails`.
30. How do you organize test files in Rails?

### Practical Questions

1. Write a unit test for a model method.
2. Implement an integration test for a user signup flow.
3. Use FactoryBot to create test data.
4. Mock an external API call in a test.
5. Test a controller action with RSpec.
6. Write a feature test with Capybara.
7. Set up test database cleaning.
8. Implement parallel test execution.
9. Measure test coverage with SimpleCov.
10. Test background jobs with ActiveJob::TestHelper.

## Deployment and DevOps

1. How do you deploy Rails applications? (Heroku, AWS, DigitalOcean)
2. Explain the use of Capistrano for deployment.
3. How do you set up CI/CD for Rails? (GitHub Actions, Jenkins)
4. What is Docker and how to containerize Rails apps?
5. Explain the use of `docker-compose` for Rails.
6. How do you handle environment variables in production?
7. What is the `dotenv` gem?
8. How do you manage secrets in Rails?
9. Explain the use of `rails credentials`.
10. How do you set up logging in Rails? (Lograge, Papertrail)
11. What is the `rails_12factor` gem?
12. How do you handle database backups in Rails?
13. Explain the use of `backup` gem.
14. How do you monitor Rails applications in production?
15. What are the differences between Puma, Unicorn, and Passenger?
16. How do you configure web servers for Rails? (Nginx, Apache)
17. Explain the use of `nginx` as a reverse proxy.
18. How do you handle SSL certificates?
19. What is Let's Encrypt and how to use it?
20. How do you scale Rails with multiple servers?
21. Explain load balancing with HAProxy.
22. How do you handle database migrations in deployment?
23. What is blue-green deployment?
24. How do you implement canary deployments for Rails?
25. Explain the use of Kubernetes for Rails.
26. How do you handle rollbacks in deployment?
27. What is the `capistrano-rollback` task?
28. How do you automate deployment with scripts?
29. Explain the use of Ansible for Rails deployment.
30. How do you monitor deployment health?

## APIs and Microservices

1. How do you build APIs in Rails? (ActionController::API)
2. Explain the difference between Rails API and full-stack apps.
3. How do you version APIs in Rails?
4. What is the `api_versioning` gem?
5. How do you handle API authentication? (JWT, OAuth)
6. Explain the use of `doorkeeper` for OAuth.
7. How do you implement GraphQL in Rails?
8. What is the `graphql-ruby` gem?
9. How do you handle API serialization? (ActiveModel::Serializers, fast_jsonapi)
10. Explain the use of `jbuilder` for JSON responses.
11. How do you implement pagination for APIs?
12. What is the `kaminari` gem for APIs?
13. How do you handle API rate limiting?
14. Explain the use of `rack-throttle`.
15. How do you test APIs in Rails?
16. What are API blueprints and how to document them?
17. Explain the use of `apipie` for API documentation.
18. How do you implement microservices with Rails?
19. What is the role of `rails engines` in microservices?
20. How do you handle inter-service communication?
21. Explain the use of message queues for microservices.
22. How do you implement service discovery?
23. What is the `consul` for Rails microservices?
24. How do you handle distributed transactions?
25. Explain saga pattern in microservices.
26. How do you monitor microservices?
27. What is the `sidekiq` for inter-service jobs?
28. How do you handle API versioning in microservices?
29. Explain the use of `trailblazer` for service objects.
30. How do you migrate from monolith to microservices?

## Real-time Features

1. How do you implement real-time features in Rails? (ActionCable)
2. Explain the WebSocket protocol and its use in Rails.
3. How do you set up ActionCable channels?
4. What is the difference between channels and connections?
5. How do you broadcast messages with ActionCable?
6. Explain the use of `ActionCable.server.broadcast`.
7. How do you handle subscriptions in ActionCable?
8. What is the `redis` adapter for ActionCable?
9. How do you test ActionCable features?
10. Explain the use of `action-cable-testing`.
11. How do you implement chat functionality with ActionCable?
12. How do you handle presence features?
13. What is the `presence` channel in ActionCable?
14. How do you secure ActionCable connections?
15. Explain authentication in ActionCable.
16. How do you handle connection lifecycle?
17. What are the callbacks in ActionCable?
18. How do you implement notifications with ActionCable?
19. Explain the use of `faye` as an alternative.
20. How do you scale ActionCable?
21. What is the `anycable` for scaling WebSockets?
22. How do you handle offline/online status?
23. Explain the use of `pusher` for real-time features.
24. How do you implement live updates in views?
25. What is Hotwire and how does it relate to real-time?
26. Explain Turbo Streams in Rails 7.
27. How do you use Turbo Frames for dynamic content?
28. How do you implement server-sent events?
29. Explain the use of `sse-rails` gem.
30. How do you handle real-time data synchronization?

## Integrations and Third-party Services

1. How do you integrate payment gateways in Rails? (Stripe, PayPal)
2. Explain the use of `stripe-ruby` gem.
3. How do you handle webhooks in Rails?
4. What is the `webhook` gem?
5. How do you integrate with external APIs?
6. Explain the use of `faraday` for HTTP requests.
7. How do you handle API rate limits?
8. What is the `httparty` gem?
9. How do you integrate with social media APIs? (Facebook, Twitter)
10. Explain OAuth for social logins.
11. How do you implement file storage with AWS S3?
12. What is the `aws-sdk-s3` gem?
13. How do you handle image processing? (ImageMagick, MiniMagick)
14. Explain the use of `carrierwave` for uploads.
15. How do you integrate with email services? (SendGrid, Mailgun)
16. What is the `sendgrid-ruby` gem?
17. How do you handle SMS integrations? (Twilio)
18. Explain the use of `twilio-ruby`.
19. How do you integrate with analytics? (Google Analytics, Mixpanel)
20. What is the `mixpanel-ruby` gem?
21. How do you handle geolocation in Rails?
22. Explain the use of `geocoder` gem.
23. How do you integrate with AI services? (OpenAI, Google AI)
24. How do you handle machine learning models in Rails?
25. Explain the use of `tensorflow.rb` for AI.
26. How do you integrate with CRM systems?
27. What is the `salesforce` gem?
28. How do you handle data import/export?
29. Explain the use of `roo` for spreadsheet handling.
30. How do you integrate with legacy systems?

## Database Optimization

1. How do you optimize database queries in Rails?
2. Explain the use of `EXPLAIN` in PostgreSQL.
3. How do you add indexes to Rails models?
4. What are composite indexes?
5. How do you handle database partitioning?
6. Explain the use of `pg_partition_manager`.
7. How do you implement database views in Rails?
8. What is the ` Scenic` gem?
9. How do you handle database constraints?
10. Explain foreign key constraints in Rails.
11. How do you implement full-text search? (PostgreSQL, Elasticsearch)
12. What is the `pg_search` gem?
13. How do you integrate Elasticsearch with Rails?
14. Explain the use of `elasticsearch-rails`.
15. How do you handle database transactions in Rails?
16. What is the difference between `transaction` and `save!`?
17. How do you implement optimistic locking?
18. Explain the `lock_version` in ActiveRecord.
19. How do you handle pessimistic locking?
20. What is the `with_lock` method?
21. How do you optimize database connections?
22. Explain connection pooling in ActiveRecord.
23. How do you handle database timeouts?
24. What is the `statement_timeout` in PostgreSQL?
25. How do you implement database archiving?
26. Explain the use of `activerecord-import` for bulk inserts.
27. How do you handle large datasets?
28. What is the `kaminari` for efficient pagination?
29. How do you implement database triggers in Rails?
30. Explain the use of `hairtrigger` gem.

## Monitoring and Logging

1. How do you implement logging in Rails?
2. Explain the use of `Rails.logger`.
3. How do you customize log formats?
4. What is the `lograge` gem?
5. How do you handle log levels in Rails?
6. Explain the use of `tagged` logging.
7. How do you monitor application health?
8. What is the `health_check` gem?
9. How do you implement error tracking? (Sentry, Rollbar)
10. Explain the use of `sentry-raven`.
11. How do you monitor database performance?
12. What is the `bullet` gem for N+1 detection?
13. How do you track user behavior? (Ahoy, Mixpanel)
14. Explain the use of `ahoy` for analytics.
15. How do you implement application metrics?
16. What is the `prometheus` for Rails?
17. How do you set up alerts for Rails apps?
18. Explain the use of `pagerduty` integration.
19. How do you monitor background jobs?
20. What is the `sidekiq-web` for monitoring.
21. How do you handle log aggregation?
22. Explain the use of `fluentd` or `logstash`.
23. How do you implement distributed tracing?
24. What is the `ddtrace` for DataDog.
25. How do you monitor API performance?
26. Explain the use of `rack-mini-profiler`.
27. How do you handle exception notification?
28. What is the `exception_notification` gem?
29. How do you implement uptime monitoring?
30. Explain the use of `pingdom` or `uptime robot`.

## Advanced Rails Features

1. How do you implement multi-tenancy in Rails?
2. Explain the use of `apartment` gem.
3. How do you handle internationalization (i18n) in depth?
4. What is the `i18n` gem and its features?
5. How do you implement localization (l10n)?
6. Explain the use of `globalize` for model translation.
7. How do you handle time zones in Rails?
8. What is the `tzinfo` gem?
9. How do you implement custom ActiveRecord types?
10. Explain the use of `ActiveRecord::Type`.
11. How do you create custom validators?
12. What is the `ActiveModel::Validator`.
13. How do you implement service objects in Rails?
14. Explain the use of `interactor` gem.
15. How do you handle complex business logic?
16. What is the `dry-rb` ecosystem?
17. How do you implement event sourcing in Rails?
18. Explain the use of `rails_event_store`.
19. How do you handle domain-driven design in Rails?
20. What is the `hanami` framework alternative?
21. How do you implement CQRS in Rails?
22. Explain command and query separation.
23. How do you handle long-running processes?
24. What is the `delayed_job` gem?
25. How do you implement state machines?
26. Explain the use of `aasm` gem.
27. How do you handle file processing asynchronously?
28. What is the `shrine` gem for uploads?
29. How do you implement search with advanced filters?
30. Explain the use of `ransack` gem.
31. How do you implement custom Rails commands?
32. What is the `thor` gem for CLI tools?
33. How do you create Rails plugins?
34. Explain the use of `rails plugin new`.
35. How do you implement custom rake tasks?
36. What is the `rake` DSL?
37. How do you handle database seeding in Rails?
38. Explain the use of `db/seeds.rb`.
39. How do you implement data migrations?
40. What is the `seedbank` gem?
41. How do you handle model serialization?
42. Explain the use of `ActiveModel::Serialization`.
43. How do you implement API versioning with headers?
44. What is the `versionist` gem?
45. How do you handle CORS in Rails APIs?
46. Explain the use of `rack-cors`.
47. How do you implement API throttling?
48. What is the `rack-attack` for APIs?
49. How do you handle API documentation?
50. Explain the use of `swagger` for Rails.
51. How do you implement hypermedia APIs?
52. What is the `roar` gem?
53. How do you handle API caching?
54. Explain the use of `rack-cache`.
55. How do you implement conditional requests?
56. What is the `etag` and `last-modified` headers?
57. How do you handle API errors gracefully?
58. Explain the use of `active_model_serializers` errors.
59. How do you implement API pagination with metadata?
60. What is the `api-pagination` gem?

### Practical Questions

1. Build a REST API endpoint for users.
2. Implement GraphQL query for posts.
3. Version an API with headers.
4. Serialize data with ActiveModel::Serializers.
5. Handle API errors with custom exception handlers.
6. Implement JWT authentication for APIs.
7. Set up CORS for API access.
8. Use JBuilder for JSON responses.
9. Implement API rate limiting.
10. Test API endpoints with RSpec.