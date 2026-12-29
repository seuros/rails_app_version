source "https://rubygems.org"

# Specify your gem's dependencies in rails_app_version.gemspec.
gemspec

gem "railties", "~> 8.1.0"

# Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
gem "rubocop-rails-omakase", require: false

gem "dotenv-rails", require: "dotenv/load"

gem "mocha", "~> 4.0"
gem "padded_cell", "~> 0.6", require: false if RUBY_ENGINE == "ruby" && RUBY_VERSION >= "4.0"
