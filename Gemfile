source "https://rubygems.org"

gem "json", "3.3.0"

gem "image_processing", "~> 1.2"
gem "aws-sdk-s3", "~> 1.243", require: false
gem "cloudinary"
gem "omniauth-facebook"
gem "omniauth-rails_csrf_protection"
gem "omniauth"
gem "omniauth-google-oauth2"
gem "resend"

gem "bcrypt"

gem "tailwindcss-rails", "~> 4.7.0"

gem "dotenv-rails"

gem "rails", "~> 8.1.4"
gem "propshaft"
gem "pg"
gem "puma", ">= 5.0"
gem "importmap-rails"
gem "turbo-rails"
gem "stimulus-rails"
gem "jbuilder"
gem "tzinfo-data", platforms: %i[ windows jruby ]
gem "solid_cache"
gem "solid_queue"
gem "solid_cable"
gem "bootsnap", require: false
gem "kamal", require: false
gem "thruster", require: false

group :development, :test do
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"
  gem "brakeman", require: false
  gem "rubocop-rails-omakase", require: false
end

group :development do
  gem "web-console"
end

group :test do
  gem "capybara"
  gem "selenium-webdriver"
end

gem "dockerfile-rails", ">= 1.7", group: :development
