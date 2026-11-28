source "https://rubygems.org"

group :tests do
  if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new("3.2.0")
    gem "json", ">= 2.21.2", "< 4", :require => false
    gem "multi_json", ">= 1.21.2", :require => false
  else
    # Older Ruby versions cannot use the MultiJSON release supporting JSON 3.
    gem "json", ">= 2.21.2", "< 3", :require => false
  end
  gem "bundler-audit", :require => false
  gem "puppetlabs_spec_helper", ">= 8.0.0", :require => false
  gem "rspec-puppet-utils", :require => false
  gem "metadata-json-lint", :require => false
  gem "puppet-blacksmith",  :require => false
  # Ruby 2.7 can only resolve Puppet Strings with a vulnerable YARD.
  # Remove the guard when dropping Puppet 7/Ruby 2.7 support.
  gem "puppet-strings", ">= 4.1.3", :require => false unless ENV["SKIP_DOCS_GEMS"] == "1"
  gem "CFPropertyList",  :require => false
  gem "rubocop-rspec",   :require => false
  gem "rubocop",         :require => false
end

# Omit Litmus from build resolution until its Bolt dependencies allow
# patched Minitar and YARD. Bundler's `without` setting only skips installation.
if Gem::Version.new(RUBY_VERSION) >= Gem::Version.new("3.1.0") && ENV["SKIP_ACCEPTANCE_GEMS"] != "1"
  group :acceptance do
    gem "puppet_litmus", "~> 2.0", :require => false
    gem "serverspec", :require => false
    # Older winrm-fs releases constrain rubyzip to the vulnerable 2.x series.
    gem "winrm-fs", ">= 1.3.7", :require => false
  end
end

if puppetversion = ENV["PUPPET_GEM_VERSION"]
  gem "puppet", puppetversion, :require => false
else
  gem "puppet", :require => false
end
