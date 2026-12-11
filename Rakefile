# require "bundler/gem_tasks"
# require "rspec/core/rake_task"

# RSpec::Core::RakeTask.new

task default: :rubocop
# task :test => :spec

lib = File.expand_path('../lib/', __FILE__)
$LOAD_PATH.unshift lib unless $LOAD_PATH.include?(lib)
require 'mediafile/version'

current_gem = "mediafile-#{MediaFile::VERSION}.gem"

file current_gem do
  sh 'gem build mediafile.gemspec'
end

desc "Build #{current_gem} (skipped if it already exists)"
task build_gem: current_gem

task :rubocop do
  sh 'bundle exec rubocop --only Lint,Bundler,Performance,Security'
end

namespace :test do
  desc 'Run rubocop with Lint, Bundler, Performance, and Security checks'
  task rubocop: :rubocop do
    sh 'echo RuboCop successful!'
  end
end

namespace :push do
  desc 'Push to rubygems'
  task rubygems: :build_gem do
    sh "gem push #{current_gem}"
  end
  desc 'Push to geminabox'
  task geminabox: :build_gem do
    sh "gem geminabox #{current_gem}"
  end
end
