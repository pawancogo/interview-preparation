# Sidekiq: Background Job Processing in Ruby on Rails

## Introduction to Sidekiq

Sidekiq is a popular background job processing library for Ruby on Rails applications. It uses Redis as its backend for storing job queues and provides efficient, multi-threaded job processing. Sidekiq is designed to handle asynchronous tasks that would otherwise block the main application thread, improving performance and user experience.

## Rails Integration: ActiveJob and Sidekiq

Rails provides ActiveJob as a framework-agnostic job queuing system. Sidekiq integrates seamlessly with ActiveJob, allowing you to write jobs once and use different backends.

### Setting Up Sidekiq in Rails

1. **Add Gems to Gemfile:**
```ruby
gem 'sidekiq'
gem 'redis'  # Required for Sidekiq
```

2. **Configure ActiveJob to use Sidekiq:**
```ruby
# config/application.rb
config.active_job.queue_adapter = :sidekiq
```

3. **Production Redis Configuration:**
```ruby
# config/initializers/sidekiq.rb
require 'sidekiq'
require 'sidekiq/web'

# Configure Redis connection with production settings
redis_config = {
  url: ENV.fetch('REDIS_URL', 'redis://localhost:6379/0'),
  network_timeout: 5,
  pool_timeout: 5,
  size: ENV.fetch('SIDEKIQ_CONCURRENCY', 25).to_i + 5, # Connection pool size
  ssl_params: { verify_mode: OpenSSL::SSL::VERIFY_NONE } # For Redis Cloud/Heroku
}

Sidekiq.configure_server do |config|
  # Redis connection
  config.redis = redis_config

  # Server-specific settings
  config.server_middleware do |chain|
    # Add request ID to all jobs for tracing
    chain.add Sidekiq::Middleware::Server::RequestId
  end

  # Error handling
  config.error_handlers << proc do |exception, context|
    # Send critical errors to error tracking service
    if exception.is_a?(StandardError) && !exception.is_a?(Sidekiq::Shutdown)
      Rails.logger.error("Sidekiq job failed: #{exception.message}")
      Rails.logger.error("Context: #{context}")
      # Error tracking service integration
      # Raven.capture_exception(exception, extra: context) # Sentry
    end
  end

  # Health check
  config.on(:startup) do
    Rails.logger.info("Sidekiq server starting up")
    Sidekiq.redis { |r| r.set('sidekiq:health_check', Time.current.to_i) }
  end

  config.on(:shutdown) do
    Rails.logger.info("Sidekiq server shutting down")
  end
end

Sidekiq.configure_client do |config|
  config.redis = redis_config
end

# Web UI configuration (production security)
if Rails.env.production?
  Sidekiq::Web.app_url = '/'
  Sidekiq::Web.use ActionDispatch::Cookies
  Sidekiq::Web.use Rails.application.config.session_store, Rails.application.config.session_options

  # Basic auth for Sidekiq web UI
  Sidekiq::Web.use Rack::Auth::Basic do |username, password|
    ActiveSupport::SecurityUtils.secure_compare(::Digest::SHA256.hexdigest(username), ::Digest::SHA256.hexdigest(ENV.fetch('SIDEKIQ_USERNAME', 'admin'))) &
    ActiveSupport::SecurityUtils.secure_compare(::Digest::SHA256.hexdigest(password), ::Digest::SHA256.hexdigest(ENV.fetch('SIDEKIQ_PASSWORD', 'password')))
  end
end
```

4. **Sidekiq Configuration File:**
```yaml
# config/sidekiq.yml
---
:concurrency: <%= ENV.fetch('SIDEKIQ_CONCURRENCY', 25) %>
:queues:
  - [critical, 10]    # High priority
  - [default, 5]      # Normal priority
  - [low, 1]          # Low priority
  - [mailers, 3]      # Email jobs
  - [maintenance, 2]  # Maintenance jobs

# Production-specific settings
:timeout: 25
:verbose: false
:daemon: true
:logfile: ./log/sidekiq.log
:pidfile: ./tmp/pids/sidekiq.pid

# Environment-specific overrides
:production:
  :concurrency: <%= ENV.fetch('SIDEKIQ_CONCURRENCY', 50) %>
  :queues:
    - [critical, 15]
    - [default, 8]
    - [low, 2]
    - [mailers, 5]
    - [maintenance, 3]
    - [reports, 2]

:staging:
  :concurrency: <%= ENV.fetch('SIDEKIQ_CONCURRENCY', 10) %>
  :queues:
    - [critical, 5]
    - [default, 3]
    - [low, 1]
    - [mailers, 2]

:development:
  :concurrency: 5
  :queues:
    - [critical, 2]
    - [default, 1]
    - [low, 1]
```

5. **Create Production-Ready ActiveJob Classes:**
```ruby
# app/jobs/application_job.rb
class ApplicationJob < ActiveJob::Base
  # Global job configuration
  self.queue_adapter = :sidekiq

  # Global retry configuration
  retry_on StandardError, wait: :exponentially_longer, attempts: 5

  # Global error handling
  rescue_from ActiveRecord::RecordNotFound do |exception|
    Rails.logger.warn("Job failed due to missing record: #{exception.message}")
    # Don't retry for missing records
  end

  rescue_from ActiveRecord::RecordInvalid do |exception|
    Rails.logger.error("Job failed due to validation: #{exception.message}")
    # Don't retry validation errors
  end

  around_perform do |job, block|
    # Add request ID for tracing
    request_id = SecureRandom.uuid
    Rails.logger.info("[#{request_id}] Starting job #{job.class.name} with args: #{job.arguments}")

    # Set thread-local request ID
    Thread.current[:request_id] = request_id

    begin
      block.call
      Rails.logger.info("[#{request_id}] Completed job #{job.class.name}")
    rescue => e
      Rails.logger.error("[#{request_id}] Job #{job.class.name} failed: #{e.message}")
      raise
    ensure
      Thread.current[:request_id] = nil
    end
  end
end

# app/jobs/user_notification_job.rb
class UserNotificationJob < ApplicationJob
  queue_as :mailers

  def perform(user_id, notification_type, data = {})
    user = User.find(user_id)
    return if user.deactivated?

    # Idempotency check
    return if already_notified?(user, notification_type, data)

    case notification_type
    when 'welcome'
      UserMailer.welcome_email(user).deliver_now
    when 'password_reset'
      UserMailer.password_reset(user, data['reset_token']).deliver_now
    when 'order_confirmation'
      OrderMailer.confirmation(user, data['order_id']).deliver_now
    end

    # Mark as notified
    mark_as_notified(user, notification_type, data)
  rescue => e
    # Log error with context
    Rails.logger.error("Notification job failed for user #{user_id}: #{e.message}")
    raise
  end

  private

  def already_notified?(user, type, data)
    # Implement idempotency logic
    cache_key = "notification:#{user.id}:#{type}:#{data.hash}"
    Rails.cache.exist?(cache_key)
  end

  def mark_as_notified(user, type, data)
    cache_key = "notification:#{user.id}:#{type}:#{data.hash}"
    Rails.cache.write(cache_key, true, expires_in: 24.hours)
  end
end
```

6. **Enqueue Jobs with Production Considerations:**
```ruby
# In controllers/services with proper error handling
class OrderService
  def self.process_order(order_id)
    order = Order.find(order_id)

    # Enqueue with priority based on order type
    queue = order.priority == 'express' ? :critical : :default

    OrderProcessingJob.set(queue: queue).perform_later(order_id)
  rescue ActiveRecord::RecordNotFound => e
    Rails.logger.warn("Attempted to process non-existent order #{order_id}")
    # Don't raise, log and continue
  rescue => e
    Rails.logger.error("Failed to enqueue order processing job: #{e.message}")
    # Could enqueue to dead letter queue or notify admin
    AdminNotificationJob.perform_later("Order processing enqueue failed: #{e.message}")
  end
end

# Scheduled jobs
class ReportScheduler
  def self.schedule_daily_reports
    # Use perform_at for precise timing
    run_time = Time.current.tomorrow.beginning_of_day + 6.hours # 6 AM tomorrow

    DailyReportJob.set(wait_until: run_time).perform_later
  rescue => e
    Rails.logger.error("Failed to schedule daily reports: #{e.message}")
    # Retry scheduling
    retry_count ||= 0
    retry_count += 1
    retry if retry_count < 3
  end
end
```

### ActiveJob vs Direct Sidekiq Workers

**ActiveJob Approach (Recommended for Rails):**
- Framework-agnostic (can switch backends easily)
- Rails conventions and callbacks
- Automatic serialization/deserialization
- Built-in retry logic
- Better testing support

**Direct Sidekiq Workers:**
- More control over Sidekiq-specific features
- Better performance (less overhead)
- Access to Sidekiq-specific options
- More complex retry strategies

## How Sidekiq Works

### Basic Architecture
- **Client**: Enqueues jobs into Redis queues
- **Server**: Processes jobs from Redis queues using multiple threads
- **Redis**: Acts as the message broker and data store

### Job Processing Flow
1. A job is created and pushed to a Redis queue
2. Sidekiq server pops jobs from the queue
3. Jobs are processed in worker threads
4. Results are handled (success/failure callbacks)

### Threading Model
Sidekiq uses a configurable number of threads (default: 25) to process jobs concurrently. Each thread can handle one job at a time, allowing for high throughput.

## Storage: Redis Backend

Sidekiq stores all job data in Redis:
- **Queues**: Lists of jobs waiting to be processed
- **Retry Set**: Jobs that failed and are scheduled for retry
- **Dead Set**: Jobs that have exhausted all retries
- **Scheduled Set**: Jobs scheduled to run at a future time
- **Worker State**: Information about running workers

Redis provides fast access and persistence options for job data.

## Job Queuing and Processing

### Enqueuing Jobs
```ruby
# Synchronous (immediate)
MyWorker.perform_async(arg1, arg2)

# Scheduled for later
MyWorker.perform_in(1.hour, arg1, arg2)

# At specific time
MyWorker.perform_at(Time.now + 1.hour, arg1, arg2)
```

### Worker Definition
```ruby
class MyWorker
  include Sidekiq::Worker

  # Worker-level options
  sidekiq_options queue: :default,      # Queue name
                  retry: 5,             # Retry attempts
                  backtrace: true,      # Include backtrace in errors
                  unique: :until_executed  # Uniqueness constraint

  def perform(arg1, arg2)
    # Job logic here
    # Access job context via self.jid, self.bid, etc.
    Rails.logger.info "Processing job #{jid}"
  end
end
```

### Production Sidekiq Configuration
```ruby
# config/initializers/sidekiq.rb
require 'sidekiq'
require 'sidekiq/web'
require 'sidekiq/cron' if defined?(Sidekiq::Cron)

# Load sidekiq.yml configuration
sidekiq_config = YAML.load_file(Rails.root.join('config', 'sidekiq.yml'))
env_config = sidekiq_config[Rails.env] || sidekiq_config['default'] || {}

# Redis configuration with production settings
redis_config = {
  url: ENV.fetch('REDIS_URL', 'redis://localhost:6379/0'),
  network_timeout: 5,
  pool_timeout: 5,
  size: env_config['concurrency'].to_i + 10, # Connection pool
  ssl_params: { verify_mode: OpenSSL::SSL::VERIFY_NONE } # For cloud Redis
}

Sidekiq.configure_server do |config|
  # Redis connection
  config.redis = redis_config

  # Load queues from config
  config.queues = env_config['queues'] || ['default']

  # Server middleware
  config.server_middleware do |chain|
    # Request ID tracking
    chain.add Sidekiq::Middleware::Server::RequestId

    # Custom logging
    chain.add CustomLoggingMiddleware
  end

  # Error handlers
  config.error_handlers << proc do |exception, context|
    # Skip shutdown errors
    next if exception.is_a?(Sidekiq::Shutdown)

    # Log to structured logger
    Rails.logger.error({
      message: 'Sidekiq job failed',
      exception: exception.message,
      backtrace: exception.backtrace&.first(10),
      context: context,
      timestamp: Time.current.iso8601
    }.to_json)

    # Send to error tracking (Sentry, Rollbar, etc.)
    if defined?(Raven)
      Raven.capture_exception(exception, extra: context)
    end
  end

  # Health checks
  config.on(:startup) do
    Rails.logger.info("Sidekiq #{Sidekiq::VERSION} starting in #{Rails.env}")
    Sidekiq.redis { |r| r.set('sidekiq:health_check', Time.current.to_i) }
  end

  config.on(:quiet) do
    Rails.logger.info("Sidekiq going quiet...")
  end

  config.on(:shutdown) do
    Rails.logger.info("Sidekiq shutting down")
  end
end

Sidekiq.configure_client do |config|
  config.redis = redis_config
end

# Web UI security for production
if Rails.env.production?
  Sidekiq::Web.app_url = '/'

  # Basic auth
  Sidekiq::Web.use Rack::Auth::Basic do |username, password|
    secure_compare(username, ENV.fetch('SIDEKIQ_USERNAME', 'admin')) &
    secure_compare(password, ENV.fetch('SIDEKIQ_PASSWORD', 'secure_password'))
  end

  # Optional: Restrict to specific IPs
  Sidekiq::Web.use Rack::Access, '/sidekiq' => lambda { |env|
    allowed_ips = ENV.fetch('SIDEKIQ_ALLOWED_IPS', '').split(',')
    client_ip = env['HTTP_X_FORWARDED_FOR']&.split(',')&.first || env['REMOTE_ADDR']
    allowed_ips.include?(client_ip)
  }
end

# Custom middleware for production logging
class CustomLoggingMiddleware
  def call(worker, job, queue)
    start_time = Time.current

    Rails.logger.info({
      message: 'Job started',
      worker: worker.class.name,
      jid: job['jid'],
      queue: queue,
      args: job['args']&.map { |arg| arg.to_s.truncate(100) },
      timestamp: start_time.iso8601
    }.to_json)

    yield

    duration = Time.current - start_time
    Rails.logger.info({
      message: 'Job completed',
      worker: worker.class.name,
      jid: job['jid'],
      duration: duration.round(3),
      timestamp: Time.current.iso8601
    }.to_json)
  rescue => e
    duration = Time.current - start_time
    Rails.logger.error({
      message: 'Job failed',
      worker: worker.class.name,
      jid: job['jid'],
      duration: duration.round(3),
      error: e.message,
      timestamp: Time.current.iso8601
    }.to_json)
    raise
  end
end

# Secure compare helper
def secure_compare(a, b)
  ActiveSupport::SecurityUtils.secure_compare(
    ::Digest::SHA256.hexdigest(a.to_s),
    ::Digest::SHA256.hexdigest(b.to_s)
  )
end
```

### Advanced Worker Patterns
```ruby
class BatchWorker
  include Sidekiq::Worker
  sidekiq_options queue: :batch, retry: 3

  def perform(batch_id)
    batch = Batch.find(batch_id)
    
    # Process items with progress tracking
    batch.items.each_with_index do |item, index|
      process_item(item)
      
      # Update progress (useful for monitoring)
      self.class.set_progress(batch_id, (index + 1) / batch.items.size.to_f)
    end
  end

  def self.set_progress(batch_id, progress)
    Sidekiq.redis do |redis|
      redis.setex("batch:#{batch_id}:progress", 3600, progress)
    end
  end
end

class PriorityWorker
  include Sidekiq::Worker
  
  # Dynamic queue selection
  def self.perform_async_with_priority(priority, *args)
    queue = case priority
            when :high then :critical
            when :medium then :default
            else :low
            end
    
    set(queue: queue).perform_async(*args)
  end
end
```

### Job Context and Metadata
Within a worker, you can access job metadata:

```ruby
class ContextAwareWorker
  include Sidekiq::Worker

  def perform(user_id)
    # Job ID - unique identifier
    job_id = jid
    
    # Queue name
    queue_name = queue
    
    # Retry count (0 for first attempt)
    retry_count = retry_count
    
    # Arguments passed to perform
    args = arguments
    
    Rails.logger.info "Job #{job_id} in queue #{queue_name}, attempt #{retry_count + 1}"
    
    # Access Redis directly if needed
    Sidekiq.redis do |redis|
      redis.set("job:#{job_id}:status", "processing")
    end
  end
end
```

### Middleware
Sidekiq uses middleware for cross-cutting concerns:

```ruby
# config/initializers/sidekiq.rb
Sidekiq.configure_server do |config|
  # Custom middleware for logging
  config.server_middleware do |chain|
    chain.add CustomLoggingMiddleware
  end
end

class CustomLoggingMiddleware
  def call(worker, job, queue)
    start_time = Time.now
    Rails.logger.info "Starting job #{job['jid']} in #{queue}"
    
    yield
    
    duration = Time.now - start_time
    Rails.logger.info "Completed job #{job['jid']} in #{duration.round(2)}s"
  rescue => e
    Rails.logger.error "Job #{job['jid']} failed: #{e.message}"
    raise
  end
end
```

## Duplicate Jobs and Handling

### How Duplicate Jobs Are Queued
Sidekiq doesn't prevent duplicate jobs by default. If the same job is enqueued multiple times, it will be processed multiple times. This can happen due to:
- User actions (double-clicking)
- Retries after failures
- Race conditions in application code

### Tackling Duplicate Jobs
The user mentioned using "uniq jobs" - this likely refers to the `sidekiq-unique-jobs` gem or similar unique job mechanisms.

#### Using sidekiq-unique-jobs
```ruby
class MyWorker
  include Sidekiq::Worker
  sidekiq_options unique: :until_executed

  def perform(arg1, arg2)
    # Job logic
  end
end
```

#### Unique Options:
- `:until_executed`: Prevents duplicate jobs until the current one **successfully executes**. 
  - If a job fails and retries, the uniqueness lock remains, preventing new identical jobs from being enqueued.
  - Only when the job completes without error (after potentially multiple retries) is the lock released.
  - This means "job finishes" refers to successful completion, not just execution of a single attempt.

- `:until_and_while_executing`: Stricter uniqueness - prevents enqueuing while job is running AND until it completes
- `:until_timeout`: Unique for a specified time period, regardless of job completion

#### Clarification on "Job Finishes"
For `unique: :until_executed`:
- The job is considered "finished" only after successful execution (no exceptions raised)
- If the job fails on attempt 1, it retries, and the lock prevents duplicates during retries
- Only after a successful run (could be after several retries) is the uniqueness constraint lifted
- Failed jobs that exhaust retries move to dead queue, and the lock is released (since they never "finished" successfully)

Example:
```ruby
class PaymentWorker
  include Sidekiq::Worker
  sidekiq_options unique: :until_executed, retry: 3

  def perform(payment_id)
    payment = Payment.find(payment_id)
    # Process payment - may fail due to network issues
    process_payment(payment)
  end
end

# If enqueued multiple times rapidly:
# - First job starts processing
# - Subsequent identical jobs are rejected due to uniqueness
# - If first job fails and retries, still unique
# - Only after successful completion can identical jobs be enqueued again
```

#### Alternative Approaches:
1. **Idempotent Jobs**: Design jobs to be safe when run multiple times
2. **Database Constraints**: Use unique constraints in the database
3. **Custom Locking**: Implement application-level locking mechanisms

## Failure Scenarios

### System Failure
When the Sidekiq server crashes or the system goes down:
- Running jobs are lost (not resumable by default)
- Queued jobs remain in Redis and will be processed when the server restarts
- Scheduled jobs remain in Redis and will run at their scheduled time
- Retry jobs will be retried according to their schedule

#### Handling Server Crashes
To make jobs more resilient to server crashes:

1. **Idempotent Design**: Ensure jobs can be safely re-run
   ```ruby
   class EmailWorker
     include Sidekiq::Worker

     def perform(user_id, email_type)
       user = User.find(user_id)
       return if user.email_sent_at.present? # Prevent duplicate sends
       
       # Send email logic
       user.update(email_sent_at: Time.current)
     end
   end
   ```

2. **Checkpointing**: Save progress periodically
   ```ruby
   class ProcessDataWorker
     include Sidekiq::Worker

     def perform(data_id)
       data = Data.find(data_id)
       data.update(processing_status: 'started')
       
       # Process in chunks with checkpoints
       data.records.each_slice(100) do |batch|
         # Process batch
         data.update(last_processed_index: batch.last.id)
       end
       
       data.update(processing_status: 'completed')
     end
   end
   ```

3. **Atomic Operations**: Use database transactions for critical updates
4. **External Monitoring**: Use tools like systemd or monitoring services to auto-restart Sidekiq

### Job Failure
When a job raises an exception:
- Sidekiq catches the exception
- Job is moved to the retry queue
- Job is retried with exponential backoff (default: up to 25 retries over ~21 days)
- After all retries are exhausted, job moves to the dead queue

#### Customizing Retry Behavior
```ruby
class MyWorker
  include Sidekiq::Worker

  sidekiq_options retry: 5  # Custom retry count
  sidekiq_options retry: false  # No retries
  sidekiq_options retry: :custom  # Custom retry logic

  def perform(arg1, arg2)
    # Job logic
  end
end
```

### Handling Failed Jobs
- **Dead Queue**: Manually inspect and requeue jobs from the Sidekiq web UI
- **Error Handling**: Use `sidekiq_retries_exhausted` hook for custom failure handling
- **Logging**: Failed jobs are logged for debugging

#### Sidekiq Hooks
Sidekiq provides lifecycle hooks to execute code at specific points in a job's lifecycle:

```ruby
class MyWorker
  include Sidekiq::Worker

  # Called when a job is enqueued
  def self.sidekiq_enqueue(job)
    Rails.logger.info "Job enqueued: #{job['jid']}"
  end

  # Called before job execution
  def self.sidekiq_perform_start(job)
    Rails.logger.info "Job started: #{job['jid']}"
  end

  # Called after successful job completion
  def self.sidekiq_perform_success(job)
    Rails.logger.info "Job completed successfully: #{job['jid']}"
  end

  # Called when job fails (before retry)
  def self.sidekiq_perform_failure(job, exception)
    Rails.logger.error "Job failed: #{job['jid']}, Error: #{exception.message}"
  end

  # Called when all retries are exhausted
  def self.sidekiq_retries_exhausted(job)
    Rails.logger.error "Job permanently failed: #{job['jid']}"
    # Send notification, cleanup, etc.
    AdminMailer.job_failed(job).deliver_later
  end

  # Called when job is retried
  def self.sidekiq_retry(job, exception)
    Rails.logger.warn "Job retry: #{job['jid']}, attempt #{job['retry_count']}"
  end

  def perform(arg1, arg2)
    # Job logic here
    raise StandardError, "Something went wrong" if rand < 0.5
  end
end
```

**Common Hook Use Cases:**
- Logging and monitoring
- Metrics collection
- Cleanup operations
- Notifications for failures
- Updating job status in database

## Edge Cases and Additional Scenarios

### Memory Leaks
- Long-running jobs can cause memory leaks
- Solution: Restart workers periodically, monitor memory usage

### Job Timeouts
- Jobs that run too long can be killed
- Configure timeout options to prevent hanging jobs

### Queue Prioritization
- Multiple queues with different priorities
- Workers can be configured to process specific queues

### Job Dependencies
- Sidekiq doesn't support job dependencies natively
- Use callbacks or external coordination for dependent jobs

### Monitoring and Alerting
- Sidekiq web UI for monitoring
- Integration with monitoring tools (New Relic, DataDog)
- Custom metrics and alerting

### Scaling Sidekiq
- Multiple Sidekiq processes on different servers
- Redis clustering for high availability
- Load balancing across multiple Redis instances

### Security Considerations
- Jobs can contain sensitive data
- Use encryption for sensitive job arguments
- Limit access to Sidekiq web UI

## Cron Jobs and Scheduling in Rails

Rails applications often need to run recurring tasks. There are several approaches to implement cron jobs in Rails, each with different trade-offs.

### 1. System Cron Jobs (Traditional Approach)

**Pros:**
- Simple and reliable
- No additional dependencies
- Runs independently of Rails application

**Cons:**
- Requires server access
- Environment management (RAILS_ENV, PATH)
- Not scalable across multiple servers
- Hard to test and manage in development

**Production Implementation:**
```bash
# Production crontab (usually managed by deployment scripts)
# File: /etc/cron.d/myapp

# Environment setup
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
RAILS_ENV=production
RAILS_ROOT=/var/www/myapp/current

# Daily cleanup at 2 AM UTC
0 2 * * * deploy /bin/bash -l -c "cd $RAILS_ROOT && bundle exec rake cleanup:old_records >> log/cron.log 2>&1"

# Weekly reports every Monday at 9 AM UTC
0 9 * * 1 deploy /bin/bash -l -c "cd $RAILS_ROOT && bundle exec rake reports:weekly >> log/cron.log 2>&1"

# Health check every 5 minutes
*/5 * * * * deploy /bin/bash -l -c "cd $RAILS_ROOT && bundle exec rake health_check >> log/cron_health.log 2>&1"

# Database backup daily at 3 AM
0 3 * * * deploy /bin/bash -l -c "cd $RAILS_ROOT && bundle exec rake db:backup >> log/cron_backup.log 2>&1"
```

**Production Rake Tasks:**
```ruby
# lib/tasks/cleanup.rake
namespace :cleanup do
  desc "Clean up old records in production"
  task old_records: :environment do
    Rails.logger.info "Starting old records cleanup"

    # Use database-specific optimizations
    case ActiveRecord::Base.connection.adapter_name
    when 'PostgreSQL'
      # Use PostgreSQL-specific cleanup
      cleanup_postgresql_records
    when 'MySQL'
      cleanup_mysql_records
    else
      # Generic cleanup
      generic_cleanup
    end

    Rails.logger.info "Old records cleanup completed"
  rescue => e
    Rails.logger.error "Cleanup failed: #{e.message}"
    raise
  end

  def cleanup_postgresql_records
    # Use efficient PostgreSQL operations
    ActiveRecord::Base.connection.execute(<<-SQL)
      DELETE FROM old_records
      WHERE created_at < NOW() - INTERVAL '30 days'
    SQL
  end

  def cleanup_mysql_records
    # MySQL-specific cleanup
    ActiveRecord::Base.connection.execute(<<-SQL)
      DELETE FROM old_records
      WHERE created_at < DATE_SUB(NOW(), INTERVAL 30 DAY)
    SQL
  end

  def generic_cleanup
    # Fallback for other databases
    OldRecord.where('created_at < ?', 30.days.ago).delete_all
  end
end

# lib/tasks/health_check.rake
namespace :health_check do
  desc "Run production health checks"
  task run: :environment do
    health_checker = HealthChecker.new
    result = health_checker.run_all_checks

    if result[:status] == :ok
      Rails.logger.info "Health check passed"
    else
      Rails.logger.error "Health check failed: #{result[:failures]}"
      # Send alert to monitoring system
      HealthAlertJob.perform_later(result)
    end
  end
end
```

### 2. Whenever Gem (DSL for Cron)

The `whenever` gem provides a Ruby DSL for writing cron jobs.

**Production Setup:**
```ruby
# Gemfile
gem 'whenever'

# Generate schedule.rb
bundle exec wheneverize .

# config/schedule.rb - Production Configuration
set :environment, ENV['RAILS_ENV'] || :production
set :output, lambda { "#{path}/log/cron.log" }
set :job_template, "/bin/bash -l -c 'cd #{path} && :job'"
set :bundle_command, 'RAILS_ENV=:environment bundle exec'

# Error handling
job_type :rake, "cd :path && :bundle_command rake :task :output"

# Production cron jobs
every 1.day, at: '2:00 am' do
  rake "cleanup:old_records"
end

every :monday, at: '9:00 am' do
  rake "reports:weekly"
end

every 1.hour do
  rake "health_check:run"
end

# Database maintenance
every :sunday, at: '3:00 am' do
  rake "db:maintenance"
end

# Conditional jobs based on environment
if environment == 'production'
  every 1.day, at: '1:00 am' do
    command "backup_database.sh"
  end

  every 15.minutes do
    rake "monitoring:check_queue_size"
  end
end

# Staging specific jobs
if environment == 'staging'
  every 1.day, at: '4:00 am' do
    rake "cleanup:staging_data"
  end
end
```

**Production Deployment:**
```ruby
# Capistrano deployment task
# config/deploy.rb
namespace :deploy do
  desc 'Update cron jobs'
  task :update_cron do
    on roles(:app) do
      within current_path do
        execute :bundle, :exec, :whenever, '--update-crontab', fetch(:application)
      end
    end
  end

  after :deploy, :update_cron

  desc 'Clear cron jobs'
  task :clear_cron do
    on roles(:app) do
      execute :bundle, :exec, :whenever, '--clear-crontab', fetch(:application)
    end
  end
end
```

**Advanced Whenever Features:**
```ruby
# config/schedule.rb
require 'tzinfo'

# Time zone handling
set :chronic_options, hours24: true
set :timezone, 'UTC'

# Complex scheduling
every '0 9-17 * * 1-5' do  # Business hours, weekdays
  rake "business_metrics:update"
end

every '30 8 1 * *' do  # First day of month at 8:30 AM
  rake "billing:monthly_cycle"
end

# Job with arguments
every 1.day do
  rake "cleanup:old_records[90]"  # Pass arguments to rake task
end

# Multiple commands
every 1.hour do
  command "echo 'Starting hourly tasks'"
  rake "cache:clear"
  rake "temp:cleanup"
  command "echo 'Hourly tasks completed'"
end

# Error handling in jobs
every 1.day do
  command "backup.sh 2>&1 | tee -a log/backup.log || echo 'Backup failed' | mail -s 'Backup Alert' admin@example.com"
end
```

### 3. Sidekiq-Cron Gem (Recommended for Sidekiq Users)

Sidekiq-Cron integrates cron-like scheduling directly with Sidekiq, storing schedules in Redis.

**What is sidekiq-cron?**
- A Sidekiq extension for recurring jobs
- Schedules are stored in Redis (survive restarts)
- Jobs are enqueued automatically by Sidekiq
- Can be managed via Sidekiq web UI
- Supports time zones and dynamic scheduling

**Setup:**
```ruby
**Setup:**
```ruby
# Gemfile
gem 'sidekiq-cron'

# config/initializers/sidekiq.rb (add to existing file)
require 'sidekiq/cron'

# Production cron job configuration
if Rails.env.production? || Rails.env.staging?
  # Load cron jobs from YAML in production
  cron_config_file = Rails.root.join('config', 'sidekiq_cron.yml')
  if File.exist?(cron_config_file)
    Sidekiq::Cron::Job.load_from_hash(YAML.load_file(cron_config_file))
  else
    # Fallback programmatic configuration
    Sidekiq::Cron::Job.create(
      name: 'production_cleanup_old_records',
      cron: '0 2 * * *',  # Daily at 2 AM UTC
      class: 'CleanupWorker',
      args: ['old_records'],
      queue: 'maintenance',
      retry: 3,
      active_job: false  # Use direct Sidekiq worker
    )

    Sidekiq::Cron::Job.create(
      name: 'production_weekly_reports',
      cron: '0 9 * * 1',  # Mondays at 9 AM UTC
      class: 'ReportWorker',
      args: ['weekly'],
      queue: 'reports',
      retry: 2,
      active_job: false
    )
  end
end
```

**Production Cron Configuration File:**
```yaml
# config/sidekiq_cron.yml
production_cleanup_old_records:
  cron: "0 2 * * *"  # 2 AM UTC daily
  class: "CleanupWorker"
  args: ["old_records"]
  queue: maintenance
  retry: 3
  enabled: true
  description: "Clean up old database records and temporary files"

production_weekly_reports:
  cron: "0 9 * * 1"  # Mondays 9 AM UTC
  class: "ReportWorker"
  args: ["weekly"]
  queue: reports
  retry: 2
  enabled: true
  description: "Generate and send weekly business reports"

production_data_backup:
  cron: "0 3 * * *"  # 3 AM UTC daily
  class: "BackupWorker"
  args: ["database"]
  queue: system
  retry: 1
  enabled: <%= ENV['ENABLE_BACKUPS'] == 'true' %>
  description: "Create database backup"

production_health_check:
  cron: "*/5 * * * *"  # Every 5 minutes
  class: "HealthCheckWorker"
  queue: monitoring
  retry: 0  # Don't retry health checks
  enabled: true
  description: "Run system health checks"

staging_cleanup:
  cron: "0 4 * * *"  # 4 AM UTC daily (different from prod)
  class: "CleanupWorker"
  args: ["old_records"]
  queue: maintenance
  retry: 2
  enabled: true
  description: "Clean up staging environment data"
```

**Production Worker Classes:**
```ruby
# app/workers/cleanup_worker.rb
class CleanupWorker
  include Sidekiq::Worker

  # Production settings
  sidekiq_options queue: :maintenance,
                  retry: 3,
                  backtrace: true,
                  unique: :until_executed

  # Add to maintenance queue in sidekiq.yml
  def perform(task_type)
    Rails.logger.info("Starting cleanup task: #{task_type}")

    case task_type
    when 'old_records'
      cleanup_old_records
    when 'temp_files'
      cleanup_temp_files
    when 'expired_sessions'
      cleanup_expired_sessions
    end

    Rails.logger.info("Completed cleanup task: #{task_type}")
  rescue => e
    # Log with context for production debugging
    Rails.logger.error("CleanupWorker failed: #{e.message}")
    Rails.logger.error("Task: #{task_type}, JID: #{jid}")
    raise
  end

  private

  def cleanup_old_records
    # Use find_in_batches for memory efficiency
    deleted_count = 0
    OldRecord.where('created_at < ?', 30.days.ago).find_in_batches(batch_size: 1000) do |batch|
      deleted_count += batch.size
      batch.each(&:destroy) # or delete_all for better performance
    end

    Rails.logger.info("Cleaned up #{deleted_count} old records")
  end

  def cleanup_temp_files
    temp_dir = Rails.root.join('tmp')
    cutoff_time = 1.day.ago

    Dir.glob("#{temp_dir}/**/*").each do |file|
      next unless File.file?(file)
      next if File.mtime(file) > cutoff_time

      File.delete(file)
      Rails.logger.debug("Deleted temp file: #{file}")
    end
  end

  def cleanup_expired_sessions
    # Clean up expired sessions from Redis/database
    expired_sessions = Session.where('expires_at < ?', Time.current)
    count = expired_sessions.delete_all
    Rails.logger.info("Cleaned up #{count} expired sessions")
  end
end

# app/workers/report_worker.rb
class ReportWorker
  include Sidekiq::Worker

  sidekiq_options queue: :reports,
                  retry: 2,
                  backtrace: true,
                  unique: :until_executed

  def perform(report_type, options = {})
    Rails.logger.info("Generating #{report_type} report")

    case report_type
    when 'weekly'
      generate_weekly_report(options)
    when 'monthly'
      generate_monthly_report(options)
    end

    Rails.logger.info("Completed #{report_type} report generation")
  rescue => e
    Rails.logger.error("ReportWorker failed: #{e.message}")
    Rails.logger.error("Report type: #{report_type}, Options: #{options}")
    raise
  end

  private

  def generate_weekly_report(options)
    # Use database transactions for consistency
    ActiveRecord::Base.transaction do
      report = WeeklyReport.create!(
        generated_at: Time.current,
        date_range: 1.week.ago..Time.current
      )

      # Generate report data
      report_data = generate_report_data(report.date_range)

      # Store report (could be in database, S3, etc.)
      store_report(report, report_data)

      # Send notifications
      notify_stakeholders(report)
    end
  end

  def generate_report_data(date_range)
    # Complex report generation logic
    # Use find_each for memory efficiency
    data = {
      users: User.where(created_at: date_range).count,
      orders: Order.where(created_at: date_range).count,
      revenue: Order.where(created_at: date_range).sum(:total)
    }

    # More complex aggregations...
    data
  end

  def store_report(report, data)
    # Store in database or cloud storage
    report.update!(data: data, status: 'completed')
  end

  def notify_stakeholders(report)
    # Send emails to stakeholders
    ReportMailer.weekly_report(report).deliver_now
  end
end
```

  def cleanup_old_records
    count = OldRecord.where('created_at < ?', 30.days.ago).delete_all
    Rails.logger.info "Cleaned up #{count} old records"
  end

  def cleanup_temp_files
    files = Dir.glob('/tmp/my_app_*')
    FileUtils.rm_rf(files)
    Rails.logger.info "Cleaned up #{files.size} temp files"
  end
end

# app/workers/report_worker.rb
class ReportWorker
  include Sidekiq::Worker
  sidekiq_options queue: :reports, retry: 1, unique: :until_executed

  def perform(report_type)
    case report_type
    when 'weekly'
      generate_weekly_report
    when 'monthly'
      generate_monthly_report
    end
  end

  private

  def generate_weekly_report
    report = ReportGenerator.new(:weekly)
    report.generate
    AdminMailer.weekly_report(report).deliver_now
  end

  def generate_monthly_report
    report = ReportGenerator.new(:monthly)
    report.generate
    AdminMailer.monthly_report(report).deliver_now
  end
end
```

**YAML Configuration:**
```yaml
# config/sidekiq_cron.yml
cleanup_old_records:
  cron: "0 2 * * *"
  class: "CleanupWorker"
  args: ["old_records"]
  queue: maintenance
  retry: 2
  enabled: true

send_weekly_reports:
  cron: "0 9 * * 1"
  class: "ReportWorker"
  args: ["weekly"]
  queue: reports
  retry: 1
  enabled: true

monthly_backup:
  cron: "0 3 1 * *"
  class: "BackupWorker"
  queue: system
  enabled: <%= ENV['ENABLE_BACKUPS'] == 'true' %>
```

**Loading YAML Config:**
```ruby
# config/initializers/sidekiq.rb
schedule_file = Rails.root.join('config', 'sidekiq_cron.yml')
if File.exist?(schedule_file)
  Sidekiq::Cron::Job.load_from_hash(YAML.load_file(schedule_file))
end
```

### 4. ActiveJob with Custom Schedulers (Production Approach)

Using ActiveJob with custom scheduling logic for complex recurring tasks:

```ruby
# app/jobs/scheduled_job.rb
class ScheduledJob < ApplicationJob
  queue_as :scheduled

  # Production settings
  retry_on StandardError, wait: :exponentially_longer, attempts: 3

  def perform(job_class, *args)
    job_class.constantize.perform_later(*args)
  rescue NameError => e
    Rails.logger.error("Invalid job class: #{job_class}")
    raise
  rescue => e
    Rails.logger.error("ScheduledJob failed: #{e.message}")
    raise
  end

  # Schedule the next run with production error handling
  def self.schedule_next_run(job_class, interval, *args)
    set(wait: interval).perform_later(job_class, *args)
  rescue => e
    Rails.logger.error("Failed to schedule #{job_class}: #{e.message}")
    # Could send notification to ops team
    OpsNotificationJob.perform_later("Scheduling failed: #{e.message}")
  end
end

# app/jobs/recurring_scheduler_job.rb
class RecurringSchedulerJob < ApplicationJob
  queue_as :system

  def perform
    # Schedule next run of itself
    self.class.set(wait: 1.hour).perform_later

    # Check and schedule other recurring jobs
    schedule_business_hourly_jobs
    schedule_daily_jobs
    schedule_weekly_jobs
  end

  private

  def schedule_business_hourly_jobs
    return unless business_hours?

    # Schedule jobs that only run during business hours
    BusinessMetricsJob.perform_later if should_run_business_metrics?
  end

  def schedule_daily_jobs
    return unless Time.current.hour == 6  # 6 AM UTC

    DailyReportJob.perform_later
    DataCleanupJob.perform_later
  end

  def schedule_weekly_jobs
    return unless Time.current.monday? && Time.current.hour == 9

    WeeklyAnalyticsJob.perform_later
  end

  def business_hours?
    # Monday to Friday, 9 AM to 6 PM UTC
    now = Time.current
    now.wday.between?(1, 5) && now.hour.between?(9, 18)
  end

  def should_run_business_metrics?
    # Throttle to every 2 hours during business hours
    last_run = Rails.cache.read('business_metrics:last_run')
    return true if last_run.nil?

    Time.current - last_run > 2.hours
  end
end

# Production scheduler initializer
# config/initializers/scheduler.rb
if Rails.env.production?
  Rails.application.config.after_initialize do
    # Schedule the recurring scheduler on application boot
    RecurringSchedulerJob.perform_later

    # Schedule other one-time jobs
    ScheduleDailyReportsJob.set(wait_until: next_business_day_9am).perform_later
  end
end

def next_business_day_9am
  time = Time.current

  # Find next Monday if today is weekend
  if time.saturday?
    time = time.next_week(:monday)
  elsif time.sunday?
    time = time.monday
  end

  # Set to 9 AM
  time.change(hour: 9, min: 0, sec: 0)
end
```

### Comparison of Approaches

| Approach | System Cron | Whenever | Sidekiq-Cron | ActiveJob Scheduler |
|----------|-------------|----------|--------------|-------------------|
| **Setup Complexity** | Low | Medium | Medium | High |
| **Rails Integration** | Poor | Good | Excellent | Excellent |
| **Scalability** | Poor | Poor | Good | Good |
| **Persistence** | System | System | Redis | Database |
| **Testing** | Difficult | Medium | Easy | Easy |
| **Monitoring** | External | External | Sidekiq UI | Custom |
| **Time Zones** | Manual | Manual | Supported | Custom |

### Best Practices for Cron Jobs

1. **Use Descriptive Names:**
```ruby
# Good
Sidekiq::Cron::Job.create(name: 'cleanup_expired_sessions_daily')

# Bad
Sidekiq::Cron::Job.create(name: 'job1')
```

2. **Handle Time Zones Properly:**
```ruby
# Set time zone in application.rb
config.time_zone = 'Eastern Time (US & Canada)'

# Or specify in job
Sidekiq::Cron::Job.create(
  name: 'daily_report',
  cron: '0 9 * * *',
  class: 'ReportWorker',
  cron_timezone: 'America/New_York'
)
```

3. **Prevent Overlapping Jobs:**
```ruby
class LongRunningWorker
  include Sidekiq::Worker
  sidekiq_options unique: :until_executed, unique_args: ->(args) { args.first }

  def perform(report_id)
    # Long running job
  end
end
```

4. **Error Handling and Logging:**
```ruby
class CronWorker
  include Sidekiq::Worker

  def perform(*args)
    Rails.logger.info "Starting cron job: #{self.class.name} with args: #{args.inspect}"

    begin
      # Job logic
      do_work(*args)
      Rails.logger.info "Completed cron job: #{self.class.name}"
    rescue => e
      Rails.logger.error "Cron job failed: #{self.class.name}, Error: #{e.message}"
      raise
    end
  end
end
```

5. **Testing Cron Jobs:**
```ruby
# spec/workers/cleanup_worker_spec.rb
require 'rails_helper'

RSpec.describe CleanupWorker do
  describe '#perform' do
    it 'cleans up old records' do
      create(:old_record, created_at: 31.days.ago)
      create(:old_record, created_at: 1.day.ago)

      expect {
        described_class.new.perform('old_records')
      }.to change(OldRecord, :count).by(-1)
    end
  end
end

# Test cron scheduling
describe 'cron job scheduling' do
  it 'schedules cleanup job correctly' do
    expect(Sidekiq::Cron::Job).to receive(:create).with(
      name: 'cleanup_old_records',
      cron: '0 2 * * *',
      class: 'CleanupWorker',
      args: ['old_records']
    )
    load Rails.root.join('config/initializers/sidekiq.rb')
  end
end
```

### Testing Sidekiq Jobs

## Interview Questions: Sidekiq

### Basic Questions
1. What is Sidekiq and why would you use it in a Rails application?
2. How does Sidekiq differ from ActiveJob?
3. Explain the role of Redis in Sidekiq.
4. How do you integrate Sidekiq with Rails ActiveJob?

### Intermediate Questions
5. How do you handle job retries in Sidekiq?
6. What are the different ways to schedule jobs in Sidekiq?
7. How do you prevent duplicate jobs from being processed?
8. Explain the difference between `perform_async` and `perform_later` in Rails.
9. How do you configure multiple queues in Sidekiq?

### Advanced Questions
10. How would you scale Sidekiq in a high-traffic application?
11. What happens to running jobs when the Sidekiq server crashes?
12. How do you monitor Sidekiq performance and handle failures?
13. Explain the threading model in Sidekiq and its implications.
14. What are Sidekiq hooks and when would you use them?
15. How does unique job locking work in sidekiq-unique-jobs?

### Tricky Questions
16. **Memory Leak Scenario**: You notice Sidekiq workers consuming increasing memory over time. What could be causing this and how would you fix it?
17. **Race Condition**: How would you handle a job that modifies the same database record that another job is processing?
18. **Job Starvation**: In a multi-queue setup, one queue is processing slowly causing other queues to starve. How do you fix this?
19. **Redis Connection Pool**: You have 10 Sidekiq processes, each with 25 threads. How do you configure Redis connection pooling?
20. **Job Priority Inversion**: How do you ensure high-priority jobs don't get stuck behind low-priority ones?
21. **Dead Letter Queue**: A job keeps failing and moving to the dead queue. How do you automatically requeue it after investigation?
22. **Time Zone Confusion**: Your cron job runs at the wrong time in production. What could be the issue?
23. **Job Serialization**: What happens if you try to serialize a complex object (like an ActiveRecord model) in a Sidekiq job?
24. **Middleware Chain**: How would you implement custom middleware to add request IDs to all jobs?
25. **Performance Bottleneck**: Sidekiq is processing jobs slowly. How do you identify and fix the bottleneck?

### Scenario-Based Questions
26. Your application needs to send 10,000 emails. How would you implement this with Sidekiq?
27. A critical job is failing repeatedly. How do you debug and fix it?
28. How do you ensure a job runs only once, even if enqueued multiple times?
29. You need to process a large CSV file. How would you break it into smaller jobs?
30. How would you implement a job that depends on the completion of another job?

## Interview Questions: Cron Jobs

### Basic Questions
1. What are cron jobs and how do they work?
2. How do you create a cron job in a Unix-like system?
3. What is the crontab file and how do you edit it?
4. What are the different ways to implement cron jobs in Rails?

### Intermediate Questions
5. How do you implement recurring tasks in a Rails application?
6. What are the advantages of using sidekiq-cron over system cron jobs?
7. How do you handle time zones in cron jobs?
8. Explain the difference between system cron, whenever gem, and sidekiq-cron.

### Advanced Questions
9. How do you ensure cron jobs don't overlap or run concurrently?
10. What happens if a cron job fails? How do you handle failures?
11. How do you test cron jobs in development environment?
12. How do you migrate existing cron jobs to sidekiq-cron?

### Tricky Questions
13. **Cron Expression Puzzle**: What does `*/15 9-17 * * 1-5` mean and when would it run?
14. **Time Zone Nightmare**: Your cron job runs at 2 AM EST but your server is in UTC. How do you fix the timing?
15. **Overlapping Jobs**: A cron job takes 2 hours to run but is scheduled every hour. What happens and how do you fix it?
16. **Environment Variables**: Your cron job fails because RAILS_ENV is not set. How do you ensure proper environment setup?
17. **Long Running Jobs**: A cron job runs for 25 hours but is scheduled daily. How do you handle this scenario?
18. **Cron Job Monitoring**: How do you monitor if your cron jobs are running successfully?
19. **Dynamic Scheduling**: How would you implement a cron job that runs at different intervals based on business logic?
20. **Cron vs Background Jobs**: When would you use a cron job vs a regularly scheduled background job?
21. **Testing Cron Logic**: How do you test the business logic of a cron job without waiting for the cron schedule?
22. **Cron Job Dependencies**: How do you ensure one cron job completes before another starts?

### Scenario-Based Questions
23. You need to run a daily report generation job. How would you implement it?
24. A cron job is running multiple times unexpectedly. How do you debug this?
25. How do you migrate cron jobs from system cron to sidekiq-cron?
26. You need to run a job every 5 minutes, but only during business hours. How do you implement this?
27. How would you handle a cron job that needs to process millions of records?

## Best Practices

### Sidekiq Best Practices
- Keep jobs small and focused
- Use idempotent operations where possible
- Monitor queue sizes and processing times
- Implement proper error handling and logging
- Use appropriate retry strategies

### Cron Job Best Practices
- Avoid overlapping jobs
- Use descriptive job names
- Test cron expressions carefully
- Monitor job execution and failures
- Consider time zone implications

## Conclusion

Sidekiq is a powerful tool for background job processing in Rails applications, offering reliability, scalability, and ease of use. Understanding its internals, failure modes, and best practices is crucial for building robust applications. Cron jobs complement Sidekiq by providing scheduling capabilities for recurring tasks.