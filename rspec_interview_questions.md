# RSpec Interview Questions

This document contains interview questions for RSpec, the testing framework for Ruby and Rails. It covers basics to advanced topics, including related gems like FactoryBot, Faker, and others. Questions are categorized by experience level: Basic, Medium, High, and Advanced.

## Basic Level

1. What is RSpec? How does it differ from other testing frameworks like Minitest?
2. How do you install RSpec in a Ruby project?
3. What is the basic structure of an RSpec test file?
4. Explain the `describe` block in RSpec.
5. What is the `it` block used for in RSpec?
6. How do you run RSpec tests?
7. What is the difference between `expect` and `should` syntax in RSpec?
8. How do you write a simple example test?
9. What are matchers in RSpec? Give examples.
10. How do you set up and tear down test data in RSpec?
11. Explain the `before` and `after` hooks.
12. What is the purpose of `let` in RSpec?
13. How do you skip or focus on specific tests?
14. What is the `pending` method in RSpec?
15. How do you generate RSpec files in Rails?

## Medium Level

1. Explain the difference between unit tests and integration tests in RSpec.
2. How do you test Rails models with RSpec?
3. What are shared examples in RSpec?
4. How do you use `context` blocks in RSpec?
5. Explain the use of `subject` in RSpec.
6. How do you test associations in Rails models?
7. What are helpers in RSpec? How do you define them?
8. How do you mock and stub in RSpec?
9. Explain the difference between `mock` and `stub`.
10. How do you test private methods in RSpec?
11. What is the `double` method in RSpec?
12. How do you test Rails controllers with RSpec?
13. Explain request specs vs controller specs.
14. How do you test views in RSpec?
15. What is Capybara and how does it integrate with RSpec?
16. How do you test mailers in RSpec?
17. Explain the use of `assigns` and `render_template` in controller tests.
18. How do you handle test data in RSpec?
19. What is FactoryBot? How do you install and use it?
20. How do you define factories in FactoryBot?
21. Explain the difference between `create` and `build` in FactoryBot.
22. How do you use traits in FactoryBot?
23. What is Faker gem? How do you use it with RSpec?
24. What is Shoulda Matchers? How do you install it?
25. How do you use Shoulda Matchers for model validations?
26. Explain `should validate_presence_of` in Shoulda Matchers.
27. How do you test associations with Shoulda Matchers?
28. What is `should belong_to` and `should have_many`?
29. How do you test callbacks with Shoulda Matchers?
30. Explain `should callback` methods.
31. How do you test scopes with Shoulda Matchers?
32. What is the `shoulda-matchers` gem for controllers?
33. How do you test routes with Shoulda Matchers?
34. How do you test background jobs with RSpec?
35. Explain the use of `ActiveJob::TestHelper`.
36. How do you test services or plain Ruby classes in RSpec?
37. What are service objects and how to test them?
38. How do you test mailers in RSpec?
39. Explain testing email delivery and content.
40. How do you test helpers in RSpec?
41. What are view specs in RSpec?
42. How do you test partials and layouts?
43. How do you test APIs with RSpec?
27. What are feature specs in RSpec?
28. How do you configure RSpec in a Rails app?
29. What is the `rails_helper.rb` file?
30. How do you run specific test files or examples?

## High Level

1. How do you implement custom matchers in RSpec?
2. Explain the use of `aggregate_failures` in RSpec.
3. How do you test exceptions in RSpec?
4. What is the `raise_error` matcher?
5. How do you test asynchronous code in RSpec?
6. Explain the use of `wait_for` or similar for async testing.
7. How do you profile RSpec tests for performance?
8. What is the `rspec-benchmark` gem?
9. How do you handle flaky tests in RSpec?
10. Explain the use of `retry` in RSpec.
11. How do you test Rails engines with RSpec?
12. What are shared contexts in RSpec?
13. How do you use `include_context`?
14. Explain the difference between `let` and `let!`.
15. How do you test file uploads in RSpec?
16. What is the `fixture_file_upload` method?
17. How do you test internationalization (i18n) in RSpec?
18. Explain the use of `I18n.locale` in tests.
19. How do you test caching in Rails with RSpec?
20. What is the `Rails.cache` testing?43. How do you test service objects in detail?
44. Explain testing business logic in services.
45. How do you test mailer previews in RSpec?
46. What are mailer specs vs integration tests?
47. How do you test background job queues?
48. Explain testing with `perform_enqueued_jobs`.
49. How do you test API versioning in RSpec?
50. What is testing GraphQL mutations?21. How do you mock external APIs in RSpec?
22. Explain the use of `WebMock` or `VCR` with RSpec.
23. How do you test database transactions in RSpec?
24. What is the `use_transactional_fixtures` option?
25. How do you implement test parallelism in RSpec?
26. What is the `parallel_tests` gem?
27. How do you measure test coverage with RSpec?
28. Explain the use of `SimpleCov`.
29. How do you debug failing RSpec tests?
30. What is the `binding.pry` in RSpec?

## Advanced Level

1. How do you extend RSpec with custom DSL?
2. Explain the RSpec configuration API.
3. How do you create custom formatters in RSpec?
4. What is the `RSpec::Core::Reporter`?
5. How do you implement custom hooks in RSpec?
6. Explain the use of `around` hooks.
7. How do you test meta-programming in RSpec?
8. What are spies in RSpec?
9. How do you use `have_received` with spies?
10. Explain the difference between mocks, stubs, and spies.
11. How do you test Rails concerns with RSpec?
12. What are the best practices for organizing RSpec tests?
13. How do you handle test data cleanup?
14. Explain the use of `DatabaseCleaner`.
15. How do you test multi-tenancy in RSpec?
16. What is the `apartment` gem testing?
17. How do you test real-time features with RSpec?
18. Explain testing ActionCable with RSpec.
19. How do you implement property-based testing in RSpec?
20. What is the `rspec-prop` gem?
21. How do you test GraphQL APIs with RSpec?
22. Explain the use of `graphql-spec` or similar.
23. How do you handle test dependencies in RSpec?
24. What is the `rspec-dependency` gem?
25. How do you contribute to RSpec?
26. Explain the RSpec plugin architecture.
27. How do you test legacy code with RSpec?
28. What strategies for refactoring tests?
29. How do you integrate RSpec with CI/CD?
30. Explain the use of `rspec_junit_formatter` for CI.

## Practical Questions

### Basic Practical

1. Write an RSpec test for a simple Ruby method that adds two numbers.
2. How do you expect an array to include a specific element?
3. Write a test that checks if a method raises an error.
4. Use `let` to define a test variable.
5. Skip a test using `pending`.

### Medium Practical

1. Write a model spec for a User model with validations using Shoulda Matchers.
2. Use FactoryBot to create a user in a test.
3. Test a controller action that renders a view and assigns variables.
4. Use Capybara to test a login form.
5. Mock a method call in a test.
6. Write a shared example for common behavior.
7. Test an association between models with Shoulda Matchers.
8. Use Faker to generate test data.
9. Test a service object for business logic.
10. Write a mailer spec to check email content and delivery.
11. Test a background job with ActiveJob::TestHelper.
12. Use Shoulda Matchers for controller routing tests.
13. Test a helper method in RSpec.
14. Write a view spec for a partial.
15. Test API endpoints with request specs.

### High Practical

1. Implement a custom matcher for email validation.
2. Test asynchronous job execution.
3. Use WebMock to stub an HTTP request.
4. Write a feature spec for user registration.
5. Test file upload with fixture files.
6. Implement test parallelism.
7. Set up SimpleCov for coverage reporting.
8. Debug a test with pry.
9. Test service object error handling.
10. Verify mailer with attachments.
11. Test job retries and failures.
12. Use VCR to record API interactions.
13. Test i18n translations in views.
14. Implement caching tests.
15. Test database transactions rollback.

### Advanced Practical

1. Create a custom RSpec formatter.
2. Test meta-programmed methods.
3. Use spies to verify method calls.
4. Test ActionCable channels.
5. Implement property-based tests.
6. Integrate RSpec with GraphQL testing.
7. Set up DatabaseCleaner for test isolation.
8. Contribute a custom RSpec extension.