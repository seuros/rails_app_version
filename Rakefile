require "bundler/setup"

require "bundler/gem_tasks"

# Load Rakefile of the dummy app
load "test/dummy/Rakefile"

if Gem.loaded_specs.key?("padded_cell")
  require "shellwords"
  Rake::Task[:test].clear
  desc "Run the test suite"
  task :test do
    sh "padded_cell", *ENV.fetch("TEST", "").split(","), *Shellwords.split(ENV.fetch("TESTOPTS", ""))
  end
end

task default: :test
