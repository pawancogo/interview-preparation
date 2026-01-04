# RSpec Complete Guide: Explanation and Interview Questions

This comprehensive guide covers RSpec from basic to advanced levels, including detailed explanations, production-level examples, and interview questions. It's designed for developers preparing for interviews and those looking to master RSpec in Ruby and Rails applications.

## What is RSpec?

RSpec is a behavior-driven development (BDD) testing framework for Ruby. It allows developers to write human-readable tests that describe the expected behavior of code. Unlike traditional testing frameworks that focus on "testing," RSpec emphasizes "specifying" what the code should do, making tests more expressive and maintainable.

Key features:
- Readable syntax using `describe`, `context`, and `it` blocks
- Powerful matchers for assertions
- Mocking and stubbing capabilities
- Integration with Rails and other Ruby frameworks
- Extensible architecture for custom matchers and helpers

## Dependencies Required

To write and run RSpec tests, you need:

1. **Ruby**: RSpec works with Ruby 2.6+ (check compatibility for latest versions)
2. **RSpec Gems**:
   - `rspec-core`: Core testing framework
   - `rspec-expectations`: Matchers for assertions
   - `rspec-mocks`: Mocking and stubbing
   - `rspec-rails`: Rails-specific integrations (for Rails apps)
3. **Optional but Recommended Gems**:
   - `factory_bot_rails`: For test data creation
   - `faker`: For generating fake data
   - `shoulda-matchers`: For one-liner Rails validations
   - `capybara`: For integration testing
   - `webmock` or `vcr`: For API mocking
   - `simplecov`: For test coverage
   - `database_cleaner`: For test database management
4. **Rails App Setup** (for Rails projects):
   - Add to Gemfile: `gem 'rspec-rails', group: [:development, :test]`
   - Run `rails generate rspec:install` to set up configuration

## Basic Concepts

### Installation and Setup

For a Ruby project:
```bash
gem install rspec
```

For a Rails app:
```ruby
# Gemfile
group :development, :test do
  gem 'rspec-rails'
end
```

```bash
bundle install
rails generate rspec:install
```

### Basic Test Structure

A simple RSpec test file (`spec/example_spec.rb`):

```ruby
RSpec.describe Calculator do
  describe '#add' do
    it 'returns the sum of two numbers' do
      calculator = Calculator.new
      result = calculator.add(2, 3)
      expect(result).to eq(5)
    end
  end
end
```

Run with: `rspec spec/example_spec.rb`

### Matchers

Matchers are assertions in RSpec:

```ruby
expect(actual).to eq(expected)      # Equality
expect(actual).to be_truthy         # Truthiness
expect(array).to include(element)   # Inclusion
expect { code }.to raise_error      # Exceptions
```

### Setup and Teardown

```ruby
RSpec.describe User do
  let(:user) { User.new(name: 'John') }

  before(:each) do
    # Runs before each test
  end

  after(:all) do
    # Runs once after all tests
  end

  it 'has a name' do
    expect(user.name).to eq('John')
  end
end
```

## Intermediate Concepts

### Model Testing

Testing Rails models with validations and associations:

```ruby
# spec/models/user_spec.rb
require 'rails_helper'

RSpec.describe User, type: :model do
  it 'is valid with valid attributes' do
    user = User.new(name: 'John', email: 'john@example.com')
    expect(user).to be_valid
  end

  it 'is not valid without a name' do
    user = User.new(email: 'john@example.com')
    expect(user).not_to be_valid
  end

  it 'has many posts' do
    association = User.reflect_on_association(:posts)
    expect(association.macro).to eq(:has_many)
  end
end
```

### Controller Testing

```ruby
# spec/controllers/users_controller_spec.rb
require 'rails_helper'

RSpec.describe UsersController, type: :controller do
  describe 'GET #index' do
    it 'returns a success response' do
      get :index
      expect(response).to be_successful
    end

    it 'assigns @users' do
      user = create(:user)
      get :index
      expect(assigns(:users)).to eq([user])
    end
  end
end
```

### Using FactoryBot

```ruby
# spec/factories/users.rb
FactoryBot.define do
  factory :user do
    name { Faker::Name.name }
    email { Faker::Internet.email }
  end
end

# In spec
let(:user) { create(:user) }
```

### Mocking and Stubbing

```ruby
let(:api_client) { double('ApiClient') }

before do
  allow(api_client).to receive(:fetch_data).and_return({ status: 'ok' })
end

it 'calls the API' do
  service = ApiService.new(api_client)
  result = service.process
  expect(api_client).to have_received(:fetch_data)
end
```

## Advanced Concepts

### Custom Matchers

```ruby
# spec/support/matchers.rb
RSpec::Matchers.define :have_valid_email do
  match do |user|
    user.email =~ /\A[^@\s]+@[^@\s]+\z/
  end
end

# Usage
expect(user).to have_valid_email
```

### Shared Examples

```ruby
# spec/support/shared_examples.rb
RSpec.shared_examples 'a votable' do
  it 'has votes' do
    expect(subject.votes).to be_an(Integer)
  end
end

# Usage
RSpec.describe Post do
  it_behaves_like 'a votable'
end
```

### Testing Asynchronous Code

```ruby
it 'sends welcome email asynchronously' do
  perform_enqueued_jobs do
    user = create(:user)
    expect { user.send_welcome_email }.to have_enqueued_job(ActionMailer::MailDeliveryJob)
  end
end
```

### Integration Testing with Capybara

```ruby
# spec/features/user_signup_spec.rb
require 'rails_helper'

RSpec.feature 'User signup', type: :feature do
  scenario 'User signs up successfully' do
    visit new_user_registration_path

    fill_in 'Name', with: 'John Doe'
    fill_in 'Email', with: 'john@example.com'
    fill_in 'Password', with: 'password'
    click_button 'Sign Up'

    expect(page).to have_content('Welcome, John Doe')
  end
end
```

### API Testing

```ruby
# spec/requests/api/v1/users_spec.rb
require 'rails_helper'

RSpec.describe 'Users API', type: :request do
  describe 'GET /api/v1/users' do
    it 'returns users' do
      create(:user)
      get '/api/v1/users'

      expect(response).to have_http_status(:success)
      expect(JSON.parse(response.body)).to be_an(Array)
    end
  end
end
```

### Testing with Shoulda Matchers

```ruby
# spec/models/user_spec.rb
describe User do
  it { should validate_presence_of(:name) }
  it { should validate_uniqueness_of(:email) }
  it { should have_many(:posts) }
  it { should callback(:normalize_name).before(:save) }
end
```

### Performance Testing

```ruby
require 'rspec-benchmark'

describe 'Performance' do
  include RSpec::Benchmark::Matchers

  it 'performs quickly' do
    expect { heavy_operation }.to perform_under(100).ms
  end
end
```

## Production-Level Examples

### Testing a Complex Service Object

```ruby
# app/services/order_processor.rb
class OrderProcessor
  def initialize(order, payment_gateway = StripeGateway.new)
    @order = order
    @payment_gateway = payment_gateway
  end

  def process
    validate_order
    charge_payment
    update_inventory
    send_confirmation
  rescue PaymentError => e
    handle_payment_failure(e)
  end

  private

  def validate_order
    raise InvalidOrderError unless @order.valid?
  end

  def charge_payment
    @payment_gateway.charge(@order.total)
  end

  def update_inventory
    @order.line_items.each { |item| item.product.decrement!(:stock) }
  end

  def send_confirmation
    OrderMailer.confirmation(@order).deliver_later
  end

  def handle_payment_failure(error)
    @order.update(status: :failed)
    AdminNotifier.payment_failed(@order, error).deliver_now
  end
end

# spec/services/order_processor_spec.rb
require 'rails_helper'

RSpec.describe OrderProcessor do
  let(:order) { create(:order) }
  let(:payment_gateway) { double('PaymentGateway') }
  let(:processor) { OrderProcessor.new(order, payment_gateway) }

  describe '#process' do
    context 'with valid order' do
      before do
        allow(payment_gateway).to receive(:charge).and_return(true)
        allow(order).to receive(:valid?).and_return(true)
      end

      it 'charges the payment' do
        processor.process
        expect(payment_gateway).to have_received(:charge).with(order.total)
      end

      it 'updates inventory' do
        expect { processor.process }.to change { order.line_items.first.product.stock }.by(-1)
      end

      it 'sends confirmation email' do
        expect { processor.process }.to have_enqueued_job(ActionMailer::MailDeliveryJob)
      end
    end

    context 'with payment failure' do
      before do
        allow(payment_gateway).to receive(:charge).and_raise(PaymentError.new('Card declined'))
        allow(order).to receive(:valid?).and_return(true)
      end

      it 'handles payment failure' do
        expect { processor.process }.to change { order.reload.status }.to('failed')
      end

      it 'sends admin notification' do
        expect { processor.process }.to have_enqueued_job(ActionMailer::MailDeliveryJob).with('AdminNotifier', 'payment_failed', 'deliver_now', order, an_instance_of(PaymentError))
      end
    end
  end
end
```

### Testing a Rails API with Authentication

```ruby
# spec/requests/api/v1/products_spec.rb
require 'rails_helper'

RSpec.describe 'Products API', type: :request do
  let(:user) { create(:user) }
  let(:auth_headers) { { 'Authorization' => "Bearer #{JWT.encode({ user_id: user.id }, Rails.application.secret_key_base)}" } }

  describe 'GET /api/v1/products' do
    let!(:product) { create(:product) }

    it 'returns products' do
      get '/api/v1/products', headers: auth_headers

      expect(response).to have_http_status(:ok)
      expect(JSON.parse(response.body)).to include(
        'id' => product.id,
        'name' => product.name
      )
    end

    it 'requires authentication' do
      get '/api/v1/products'

      expect(response).to have_http_status(:unauthorized)
    end
  end

  describe 'POST /api/v1/products' do
    let(:valid_params) { { product: { name: 'New Product', price: 29.99 } } }

    context 'with valid params' do
      it 'creates a product' do
        expect {
          post '/api/v1/products', params: valid_params, headers: auth_headers
        }.to change(Product, :count).by(1)

        expect(response).to have_http_status(:created)
      end
    end

    context 'with invalid params' do
      let(:invalid_params) { { product: { name: '', price: -10 } } }

      it 'returns errors' do
        post '/api/v1/products', params: invalid_params, headers: auth_headers

        expect(response).to have_http_status(:unprocessable_entity)
        expect(JSON.parse(response.body)).to have_key('errors')
      end
    end
  end
end
```

### Testing Background Jobs with Sidekiq

```ruby
# app/jobs/send_newsletter_job.rb
class SendNewsletterJob < ApplicationJob
  queue_as :default

  def perform(user_ids)
    users = User.where(id: user_ids)
    users.each do |user|
      NewsletterMailer.weekly_digest(user).deliver_later
    end
  end
end

# spec/jobs/send_newsletter_job_spec.rb
require 'rails_helper'

RSpec.describe SendNewsletterJob, type: :job do
  let(:users) { create_list(:user, 3) }
  let(:user_ids) { users.map(&:id) }

  it 'queues the job' do
    expect {
      SendNewsletterJob.perform_later(user_ids)
    }.to have_enqueued_job(SendNewsletterJob).with(user_ids)
  end

  it 'sends newsletters' do
    perform_enqueued_jobs do
      SendNewsletterJob.perform_later(user_ids)
    end

    users.each do |user|
      expect(ActionMailer::Base.deliveries).to include(
        have_attributes(to: [user.email], subject: 'Weekly Digest')
      )
    end
  end

  it 'retries on failure' do
    allow(NewsletterMailer).to receive(:weekly_digest).and_raise(StandardError)

    perform_enqueued_jobs do
      SendNewsletterJob.perform_later(user_ids)
    end

    expect(SendNewsletterJob).to have_been_enqueued.at_least(:twice)
  end
end
```

## Best Practices for Production

1. **Test Coverage**: Aim for 90%+ coverage using SimpleCov
2. **Fast Tests**: Keep unit tests under 100ms, integration under 1s
3. **Isolation**: Use DatabaseCleaner for clean test databases
4. **CI/CD Integration**: Run tests on every commit
5. **Mock External Services**: Use WebMock/VCR for APIs
6. **Descriptive Names**: Use clear `describe` and `it` blocks
7. **DRY Principle**: Use shared examples and custom matchers
8. **Continuous Refactoring**: Keep tests maintainable

## Conclusion

RSpec is a powerful tool for ensuring code quality in Ruby and Rails applications. Starting from basic assertions to complex integration tests, it supports the full testing pyramid. With proper setup and best practices, RSpec helps catch bugs early and facilitates confident refactoring in production environments.

# RSpec Interview Questions

This section contains interview questions for RSpec, the testing framework for Ruby and Rails. It covers basics to advanced topics, including related gems like FactoryBot, Faker, and others. Questions are categorized by experience level: Basic, Medium, High, and Advanced.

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