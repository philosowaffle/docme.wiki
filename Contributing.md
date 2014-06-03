###General Development

* Check out the project from Github
* Create a branch named `issue-#`
* Add your feature
* Write unit tests
* Run `rubocop` from the project root directory and fix any errors, read more about rubocop [here](https://github.com/bbatsov/rubocop)
* Run `rake test`
* Run `bundle install` followed by `bundle exec rake` and `bundle exec rubocop` ensure everything completes successfully.

###Full Test

* `gem build docme.gemspec`
* `sudo gem install docme-<version>.gem`
* `docme test` from the root project directory
* Look to see that a `docme_site` folder is created and open the `index.html` file in the browser to confirm everything built correctly.

Finally, push your branch out and submit a pull request.