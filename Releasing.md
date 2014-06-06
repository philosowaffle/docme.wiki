* Remove `SNAPSHOT` in gemspec version
* Update the date field in gemspec
* `bundle install'
* 'bundle exec rake'
* 'bundle exec rubocop'
* `gem build docme.gemspec`
* `gem install ./docme-<version>.gem`
* `docme` confirm output of all expected files
* Commit and submit pull request to master
* Confirm travis builds successfully.
* Merge to master.
* Checkout master and tag the release.
* `gem build docme.gemspec`
* `gem push docme.<version>.gem`
* `gem list -r docme` ensure proper version is now available (this can take a couple tries)
* 'sudo gem uninstall docme' uninstall local docme
* `gem list docme` check that docme is no longer installed locally
* `gem install docme`
* `gem list docme` check version is correct
* 'docme' check that the gem generates the proper `docme_site`
* Change version to a `SNAPSHOT` version in the gemspec
* push to master
