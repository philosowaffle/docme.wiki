###General Development

* Create and issue [here](https://github.com/philosowaffle/docme/issues?milestone=&page=1&state=open), or choose an issue to work on.
* Choose an appropriate milestone if none is selected and assign it to yourself
* Check out the project from Github
* Create a branch named `issue-#`
* Add your feature
* Write unit tests
* Run `rubocop` from the project root directory and fix any errors, read more about rubocop [here](https://github.com/bbatsov/rubocop)
* Run `rake test`
* Run `bundle install` followed by `bundle exec rake` and `bundle exec rubocop` ensure everything completes successfully.  NOTE: The `docme_site` folder should be deleted before running tests if it exists.

###Full Test

* `gem build docme.gemspec`
* `sudo gem install docme-<version>.gem`
* `docme test` from the root project directory
* Look to see that a `docme_site` folder is created and open the `index.html` file in the browser to confirm everything built correctly.

###Pull Request

* Finally, push your branch out and submit a pull request.
* On the pull request page you should be able to see if travis builds your changes successfully.  If there are problems with the build, make the fix and push new commits out to your same branch.  Travis will try to build again.