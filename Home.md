## Installing Push Docs

Official instructions for tile partners can be found here as well: [Pivotal Cloud Foundry Partners Template] (https://github.com/pivotal-cf/docs-partners-template#zero-to-bookbinder)

Clone the repos into the same working directory:

- [PCF Services Docs](https://github.com/pivotal-cf/docs-book-pcfservices)
- [PCF Docs Layout Repo (required)](https://github.com/pivotal-cf/docs-layout-repo)
- [PCF Push Notifications Docs](https://github.com/cfmobile/docs-push-notifications)

Useful instructions are found in the [Bookbinder repo](https://github.com/pivotal-cf/bookbinder)

## Prerequisite Tech
**Install brew**

1. Instructions for installing Brew can be found here: [https://brew.sh/](https://brew.sh/)

**Update Ruby on OS X**

1. Install the latest ruby `brew install ruby`
2. You'll probably need to symlink it to override the native OS X ruby `brew link --overwrite ruby`

**Install RVM**

The bookbinder repos and their gems sometimes don't compile nicely under `ruby 2.4.0`, so to make life easier we're going to install RVM (Ruby Version Manager) using the instructions found here: [https://rvm.io/](https://rvm.io/)

1. Install ruby 2.3.0 `rvm install 2.3.0`
2. Switch your ruby to 2.3.0 `rvm use 2.3.0`
3. Double-check your ruby version `ruby -v`

A few notes:

* You'll need to `brew install gpg` to get past the first installation step
* Definitely look at the warnings about your `.bash_profile` and `PATH`, more info about troubleshooting [here](http://superuser.com/questions/852093/rvm-wants-me-to-edit-path-in-bash-profile-i-fear-it-is-a-mess)
* If you run into a OpenSSL issue when trying to install gems, you need to:
	1. add `export PKG_CONFIG_PATH=/usr/local/opt/openssl/lib/pkgconfig:/usr/local/lib/pkgconfig` to end of `.bash_profile`
	2. `rvm pkg install openssl`  and `rvm reinstall all --force` <- that's going to take a WHILE

**Installation**

1. Access the folder where you cloned the PCF Services docs repo: `cd docs-books-pcfservices`
2. Run `bundle install`
	* If it fails on the `json` gem, do a separate command `gem install json`, delete `Gemfile.lock` and try again
3. Run `bundle exec bookbinder generate docs-book-pcfservices` ?
4. Then run `bookbinder bind local`
	5. You're now ready to run the docs locally. You have two options:
	1. Go into the `final_app` folder, do a `bundle install` and execute `rackup`
	2. Stay in the same folder and run `bundle exec bookbinder watch`