# frozen_string_literal: true

source 'https://rubygems.org'

gemspec

gem "webrick"

group :maintenance, optional: true do
  gem "rubocop", require: false
  gem "rubocop-packaging", require: false
end

group :doc do
  gem 'rdoc'
end

group :test do
  gem 'minitest'
  gem 'bake-test-external', '~> 0.1.3'
end

# Seal CI: stdlib that newer Rubies (current JRuby, TruffleRuby head) no longer
# ship as default gems; rack's lib and tests require them.
if RUBY_VERSION >= "3.4"
  gem "base64"
  gem "cgi"
  gem "logger"
  gem "ostruct"
end
