# frozen_string_literal: true

source "https://rubygems.org"
git_source(:github) { |repo_name| "https://github.com/#{repo_name}" }

branch = ENV.fetch("SOLIDUS_BRANCH", "v4.7")
git "https://github.com/solidusio/solidus.git", branch: branch do
  gem "solidus_core"
  gem "solidus_backend"
  gem "solidus_api"
  gem "solidus_sample"

  if (branch == "main") || (branch >= "v4.4")
    gem "solidus_legacy_promotions"
  end
end

rails_version = ENV.fetch("RAILS_VERSION", "8.0")
gem "rails", "~> #{rails_version}.0"

# Rails 8.0 passes an option to `JSON.generate` that json 3 rejects.
gem "json", "< 3" if rails_version == "8.0"

# Runtime dependencies of the Solidus storefront.
gem "importmap-rails"
gem "responders"
gem "stimulus-rails"
gem "tailwindcss-rails", "~> 3.0"
gem "turbo-rails"
gem "view_component", "~> 3.0"

# Provides basic authentication functionality for testing parts of your engine
gem "solidus_auth_devise"

case ENV["DB"]
when "mysql"
  gem "mysql2"
when "postgresql"
  gem "pg"
else
  gem "sqlite3"
end

group :development, :test do
  gem "pry"
  gem "pry-stack_explorer"
  gem "pry-byebug"

  # FIXME:
  # Once a new version of `solidus_dev_support` is released to RubyGems, we can
  # use that.
  gem "solidus_dev_support",
    github: "solidusio/solidus_dev_support",
    branch: "main"

  # FIXME:
  # Chrome 158 and later fail on reset without this unreleased fix. Once a new
  # version of `capybara` is released to RubyGems, we can use that.
  gem "capybara",
    github: "teamcapybara/capybara",
    ref: "0a1a87bb"
end

gemspec

# Use a local Gemfile to include development dependencies that might not be
# relevant for the project or for other contributors, e.g. pry-byebug.
#
# We use `send` instead of calling `eval_gemfile` to work around an issue with
# how Dependabot parses projects: https://github.com/dependabot/dependabot-core/issues/1658.
send(:eval_gemfile, "Gemfile-local") if File.exist? "Gemfile-local"
