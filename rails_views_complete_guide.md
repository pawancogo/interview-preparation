# Rails Views: Complete Guide

## What are Views in Rails?

Views in Ruby on Rails are responsible for presenting data to users. They handle the presentation layer of your application, rendering HTML, JSON, XML, or other formats. Views work with controllers to display the results of actions.

### MVC Architecture Context
- **Model**: Handles data and business logic
- **View**: Presents data to users (HTML, JSON, etc.)
- **Controller**: Coordinates between Model and View

### Key Concepts
- **Templates**: ERB files that mix Ruby and HTML
- **Layouts**: Wrapper templates for consistent structure
- **Partials**: Reusable view components
- **Helpers**: Utility methods for common view operations
- **Assets**: CSS, JavaScript, and image files

## ERB Templates

### Basic Syntax

```erb
<!-- app/views/users/show.html.erb -->
<h1><%= @user.name %></h1>
<p>Email: <%= @user.email %></p>
<p>Member since: <%= @user.created_at.strftime("%B %d, %Y") %></p>
```

### ERB Tags

```erb
<% Ruby code - executes but doesn't output %>
<%= Ruby expression - executes and outputs %>
<%== Raw output (no HTML escaping) %>
<%# Comment - not executed %>
```

### Common ERB Patterns

```erb
<!-- Conditional rendering -->
<% if @user.admin? %>
  <div class="admin-badge">Admin</div>
<% else %>
  <div class="user-badge">User</div>
<% end %>

<!-- Loops -->
<% @posts.each do |post| %>
  <div class="post">
    <h2><%= post.title %></h2>
    <p><%= post.content %></p>
  </div>
<% end %>

<!-- Safe output vs raw output -->
<%= @user.bio %>        <!-- Escaped HTML -->
<%== @user.bio %>       <!-- Raw HTML (dangerous!) -->
<%= raw @user.bio %>    <!-- Raw HTML (explicit) -->
```

## Layouts

### Application Layout

```erb
<!-- app/views/layouts/application.html.erb -->
<!DOCTYPE html>
<html>
<head>
  <title><%= yield(:title) %> - MyApp</title>
  <%= csrf_meta_tags %>
  <%= csp_meta_tag %>
  <%= stylesheet_link_tag 'application', media: 'all' %>
  <%= javascript_include_tag 'application' %>
</head>
<body>
  <header>
    <%= render 'shared/header' %>
  </header>

  <main>
    <%= yield %>
  </main>

  <footer>
    <%= render 'shared/footer' %>
  </footer>
</body>
</html>
```

### Controller-Specific Layouts

```ruby
# app/controllers/admin_controller.rb
class AdminController < ApplicationController
  layout 'admin'
end

# app/views/layouts/admin.html.erb
<!DOCTYPE html>
<html>
<head>
  <title>Admin - <%= yield(:title) %></title>
  <%= stylesheet_link_tag 'admin' %>
</head>
<body class="admin">
  <nav class="admin-nav">
    <%= render 'admin/navigation' %>
  </nav>
  <div class="admin-content">
    <%= yield %>
  </div>
</body>
</html>
```

### Dynamic Layouts

```ruby
class PostsController < ApplicationController
  layout :choose_layout

  private

  def choose_layout
    if current_user&.admin?
      'admin'
    elsif action_name == 'show'
      'single_column'
    else
      'application'
    end
  end
end
```

## Partials

### Basic Partials

```erb
<!-- app/views/posts/_post.html.erb -->
<div class="post">
  <h2><%= post.title %></h2>
  <p><%= post.content %></p>
  <small>By <%= post.user.name %></small>
</div>
```

```erb
<!-- app/views/posts/index.html.erb -->
<h1>Posts</h1>
<% @posts.each do |post| %>
  <%= render 'post', post: post %>
<% end %>
```

### Partial with Locals

```erb
<!-- app/views/shared/_form_errors.html.erb -->
<% if object.errors.any? %>
  <div class="error-messages">
    <h3>Please fix the following errors:</h3>
    <ul>
      <% object.errors.full_messages.each do |message| %>
        <li><%= message %></li>
      <% end %>
    </ul>
  </div>
<% end %>
```

```erb
<!-- Usage -->
<%= render 'shared/form_errors', object: @user %>
```

### Collection Partials

```erb
<!-- app/views/posts/index.html.erb -->
<h1>Posts</h1>
<%= render @posts %>  <!-- Renders _post.html.erb for each post -->
```

### Partial with Counter

```erb
<!-- app/views/posts/_post.html.erb -->
<div class="post <%= 'first' if post_counter == 0 %>">
  <h2><%= post.title %></h2>
  <p><%= post.content %></p>
  <span class="counter"><%= post_counter + 1 %></span>
</div>
```

## View Helpers

### URL Helpers

```erb
<%= link_to 'Home', root_path %>
<%= link_to 'Profile', user_path(@user) %>
<%= link_to 'Edit', edit_user_path(@user) %>
<%= link_to 'Delete', user_path(@user), method: :delete, data: { confirm: 'Are you sure?' } %>

<%= button_to 'Delete', user_path(@user), method: :delete %>
```

### Form Helpers

```erb
<!-- app/views/users/_form.html.erb -->
<%= form_with model: @user do |form| %>
  <div>
    <%= form.label :name %>
    <%= form.text_field :name %>
  </div>

  <div>
    <%= form.label :email %>
    <%= form.email_field :email %>
  </div>

  <div>
    <%= form.label :password %>
    <%= form.password_field :password %>
  </div>

  <div>
    <%= form.submit %>
  </div>
<% end %>
```

### Number and Date Helpers

```erb
<%= number_to_currency(@product.price) %>        <!-- $1,234.56 -->
<%= number_to_percentage(85.5) %>                 <!-- 85.500% -->
<%= number_to_human_size(1234567) %>              <!-- 1.18 MB -->

<%= time_ago_in_words(@post.created_at) %>        <!-- 3 days ago -->
<%= distance_of_time_in_words_to_now(@event.date) %> <!-- 2 hours from now -->
```

### Text Helpers

```erb
<%= truncate(@article.content, length: 100) %>
<%= excerpt(@article.content, 'rails', radius: 10) %>
<%= highlight(@text, 'rails') %>
<%= simple_format(@text) %>
<%= pluralize(3, 'person') %>  <!-- 3 people -->
```

### Asset Helpers

```erb
<%= stylesheet_link_tag 'application' %>
<%= javascript_include_tag 'application' %>
<%= image_tag 'logo.png' %>
<%= favicon_link_tag 'favicon.ico' %>
<%= video_tag 'movie.mp4' %>
<%= audio_tag 'song.mp3' %>
```

## Content Management

### content_for and yield

```erb
<!-- app/views/layouts/application.html.erb -->
<!DOCTYPE html>
<html>
<head>
  <title><%= yield(:title) || 'MyApp' %></title>
  <%= yield :head %>
</head>
<body>
  <%= yield %>
  <%= yield :footer %>
</body>
</html>
```

```erb
<!-- app/views/posts/show.html.erb -->
<% content_for :title do %>
  <%= @post.title %>
<% end %>

<% content_for :head do %>
  <%= stylesheet_link_tag 'posts' %>
<% end %>

<h1><%= @post.title %></h1>
<p><%= @post.content %></p>

<% content_for :footer do %>
  <div class="post-footer">
    <%= render 'shared/social_share' %>
  </div>
<% end %>
```

### provide and yield

```erb
<!-- Similar to content_for but can be overridden -->
<% provide :title, @post.title %>
<% provide :meta_description, truncate(@post.content, length: 160) %>
```

## Forms

### Basic Forms

```erb
<!-- app/views/users/new.html.erb -->
<%= form_with model: @user, url: users_path do |form| %>
  <%= form.text_field :name %>
  <%= form.email_field :email %>
  <%= form.submit 'Create User' %>
<% end %>
```

### Form with Associations

```erb
<!-- app/views/posts/_form.html.erb -->
<%= form_with model: @post do |form| %>
  <%= form.text_field :title %>
  <%= form.text_area :content %>

  <%= form.collection_select :category_id, Category.all, :id, :name %>

  <%= form.fields_for :comments do |comment_form| %>
    <%= comment_form.text_area :content %>
  <% end %>

  <%= form.submit %>
<% end %>
```

### Form Builders

```ruby
# app/helpers/form_builder.rb
class CustomFormBuilder < ActionView::Helpers::FormBuilder
  def error_message(method, options = {})
    if object.errors.include?(method)
      @template.content_tag(:span, object.errors.full_messages_for(method).first, class: 'error')
    end
  end

  def labeled_field(method, options = {})
    @template.content_tag(:div, class: 'field') do
      label(method) + send(options[:as] || :text_field, method, options.except(:as))
    end
  end
end
```

```erb
<!-- Usage -->
<%= form_with model: @user, builder: CustomFormBuilder do |form| %>
  <%= form.labeled_field :name %>
  <%= form.error_message :name %>
<% end %>
```

## Asset Pipeline

### Asset Organization

```
app/assets/
├── stylesheets/
│   ├── application.css
│   ├── users.css
│   └── posts.css
├── javascripts/
│   ├── application.js
│   ├── users.js
│   └── posts.js
└── images/
    ├── logo.png
    └── icons/
```

### Sprockets Directives

```css
/* app/assets/stylesheets/application.css */
/*
 *= require_self
 *= require_tree .
 *= require_directory ./plugins
 *= require jquery
 *= require bootstrap
 */
```

```javascript
// app/assets/javascripts/application.js
//= require jquery
//= require jquery_ujs
//= require_tree .
//= require_self
```

### Asset Precompilation

```ruby
# config/initializers/assets.rb
Rails.application.config.assets.precompile += %w(
  admin.css
  admin.js
  print.css
)
```

### Asset URLs

```erb
<%= asset_path 'logo.png' %>           <!-- /assets/logo-123abc.png -->
<%= asset_url 'logo.png' %>            <!-- http://cdn.example.com/assets/logo-123abc.png -->
<%= image_path 'logo.png' %>           <!-- /assets/logo-123abc.png -->
<%= stylesheet_path 'application' %>   <!-- /assets/application-123abc.css -->
```

## View Caching

### Fragment Caching

```erb
<!-- app/views/posts/index.html.erb -->
<% @posts.each do |post| %>
  <% cache post do %>
    <%= render post %>
  <% end %>
<% end %>
```

### Russian Doll Caching

```erb
<!-- app/views/posts/_post.html.erb -->
<% cache [post, post.user] do %>
  <div class="post">
    <% cache [post, 'title'] do %>
      <h2><%= post.title %></h2>
    <% end %>

    <% cache [post, 'content'] do %>
      <p><%= post.content %></p>
    <% end %>

    <% cache [post.user, 'avatar'] do %>
      <%= image_tag post.user.avatar_url %>
    <% end %>
  </div>
<% end %>
```

### Conditional Caching

```erb
<% cache post, skip_digest: true if post.published? do %>
  <%= render post %>
<% end %>
```

### Cache Keys

```ruby
# app/models/post.rb
class Post < ApplicationRecord
  def cache_key
    "posts/#{id}-#{updated_at.to_i}"
  end
end
```

## Advanced View Concepts

### View Components (Rails 7+)

```ruby
# app/components/post_component.rb
class PostComponent < ViewComponent::Base
  def initialize(post:)
    @post = post
  end

  def call
    content_tag :div, class: 'post' do
      content_tag(:h2, @post.title) +
      content_tag(:p, @post.content)
    end
  end
end
```

```erb
<!-- Usage -->
<%= render PostComponent.new(post: @post) %>
```

### Decorators/Presenters

```ruby
# app/decorators/post_decorator.rb
class PostDecorator < SimpleDelegator
  def formatted_created_at
    created_at.strftime("%B %d, %Y at %I:%M %p")
  end

  def truncated_content
    content.truncate(200)
  end

  def author_name
    user.name.titleize
  end
end
```

```erb
<!-- Usage -->
<% decorated_post = PostDecorator.new(@post) %>
<h1><%= decorated_post.title %></h1>
<p>By <%= decorated_post.author_name %> on <%= decorated_post.formatted_created_at %></p>
<p><%= decorated_post.truncated_content %></p>
```

### Custom Helpers

```ruby
# app/helpers/application_helper.rb
module ApplicationHelper
  def page_title(title = nil)
    if title.present?
      content_for :title, title
    else
      content_for?(:title) ? yield(:title) : 'MyApp'
    end
  end

  def nav_link_to(name, path, options = {})
    classes = [options[:class]]
    classes << 'active' if current_page?(path)
    link_to name, path, options.merge(class: classes.compact.join(' '))
  end

  def flash_messages
    flash.map do |type, message|
      content_tag :div, message, class: "alert alert-#{type}"
    end.join.html_safe
  end
end
```

### View Inheritance

```ruby
# app/views/application_view.rb
class ApplicationView < ActionView::Base
  def page_title
    content_for?(:title) ? content_for(:title) : default_title
  end

  def default_title
    'MyApp'
  end
end
```

## JSON and API Views

### Jbuilder

```ruby
# app/views/posts/index.json.jbuilder
json.posts @posts do |post|
  json.id post.id
  json.title post.title
  json.content post.content
  json.created_at post.created_at

  json.user do
    json.id post.user.id
    json.name post.user.name
  end

  json.comments post.comments do |comment|
    json.id comment.id
    json.content comment.content
  end
end

json.meta do
  json.total_count @posts.total_count
  json.current_page @posts.current_page
end
```

### Active Model Serializers

```ruby
# app/serializers/post_serializer.rb
class PostSerializer < ActiveModel::Serializer
  attributes :id, :title, :content, :created_at

  belongs_to :user
  has_many :comments

  def created_at
    object.created_at.strftime('%Y-%m-%d %H:%M:%S')
  end
end
```

## Production Considerations

### Asset Optimization

```ruby
# config/environments/production.rb
Rails.application.configure do
  # Enable asset compression
  config.assets.compress = true

  # Enable asset digest
  config.assets.digest = true

  # CDN configuration
  config.action_controller.asset_host = 'https://cdn.example.com'

  # Precompile additional assets
  config.assets.precompile += %w( admin.css admin.js )
end
```

### View Performance

```ruby
# Use view caching for expensive operations
<% cache ['posts', @posts.maximum(:updated_at)] do %>
  <%= render @posts %>
<% end %>

# Avoid N+1 queries in views
# Bad
<% @posts.each do |post| %>
  <%= post.user.name %>
<% end %>

# Good - use includes in controller
<% @posts.each do |post| %>
  <%= post.user.name %>  <!-- Already loaded -->
<% end %>
```

### Content Security Policy

```ruby
# config/initializers/content_security_policy.rb
Rails.application.config.content_security_policy do |policy|
  policy.default_src :self, :https
  policy.font_src    :self, :https, :data
  policy.img_src     :self, :https, :data
  policy.object_src  :none
  policy.script_src  :self, :https
  policy.style_src   :self, :https

  # Specify URI for violation reports
  policy.report_uri "/csp-violation-report-endpoint"
end
```

### View Testing

```ruby
# spec/views/posts/show.html.erb_spec.rb
require 'rails_helper'

RSpec.describe "posts/show", type: :view do
  it "displays the post title" do
    assign(:post, create(:post, title: "Test Post"))
    render
    expect(rendered).to include("Test Post")
  end
end
```

### Error Handling in Views

```erb
<!-- Graceful error handling -->
<% begin %>
  <%= @user.profile.avatar_url %>
<% rescue NoMethodError %>
  <%= image_tag 'default-avatar.png' %>
<% end %>

<!-- Using rescue in ERB -->
<%= @user.profile&.avatar_url || image_tag('default-avatar.png') %>
```

### Internationalization (I18n)

```erb
<!-- app/views/posts/show.html.erb -->
<h1><%= t('.title', post: @post.title) %></h1>
<p><%= t('.published_at', time: l(@post.created_at, format: :long)) %></p>

<!-- config/locales/en.yml -->
en:
  posts:
    show:
      title: "%{post}"
      published_at: "Published at %{time}"
```

### View Instrumentation

```ruby
# config/initializers/view_instrumentation.rb
ActiveSupport::Notifications.subscribe "render_template.action_view" do |name, start, finish, id, payload|
  duration = (finish - start) * 1000
  Rails.logger.info "Rendered #{payload[:identifier]} in #{duration.round(2)}ms"
end

ActiveSupport::Notifications.subscribe "render_partial.action_view" do |name, start, finish, id, payload|
  duration = (finish - start) * 1000
  if duration > 100  # Log slow partials
    Rails.logger.warn "Slow partial #{payload[:identifier]} took #{duration.round(2)}ms"
  end
end
```

This comprehensive guide covers all aspects of Rails views from basic ERB templates to advanced production-ready concepts. Views are the presentation layer that users interact with, so mastering them is crucial for building great Rails applications.