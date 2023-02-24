## Maintenance

The workflow is to update and build the website locally, then push the changes to the Github repository.


### 1. Install jekyll locally

The website is built by jekyll, so we need to install jekyll locally.

(one-time installation) First [Install `Homebrew` package](https://brew.sh) in the terminal/command if it's not available yet.

(one-time installation) Then [install ruby](https://stackoverflow.com/questions/51126403/you-dont-have-write-permissions-for-the-library-ruby-gems-2-3-0-directory-ma) through terminal/command. Install customizd ruby in addition to the default ruby.

```
brew install chruby ruby-install

ruby-install ruby

echo 'source /usr/local/opt/chruby/share/chruby/auto.sh' >>~/.bash_profile
```

(may need to repeat every time) [Switch from](https://stackoverflow.com/questions/37058625/chruby-not-changing-to-the-proper-version-of-ruby-according-to-the-value-in-rub) default ruby to the customized ruby.

```
source /usr/local/opt/chruby/share/chruby/chruby.sh 

chruby ruby-3.1.2 

source /usr/local/opt/chruby/share/chruby/auto.sh
```

(one-time installation) Install jekyll.

```
gem install bundler jekyll
```

### 2. Clone the site repo to local machine

```
# move to the local directory
cd <path to the local directory>  

# clone the remote repo to the local directory
gh repo clone <repo name>

# move to the cloned repo
cd <repo name> 
```

### 3. Build the website locally

```
# move to the local repo directory

# start website locally
bundle exec jekyll serve --livereload

# add if error "Load error: cannot load such file – webrick"
bundle add webrick

# open website in local browser
# Server address: http://127.0.0.1:4000/

# make changes (see details in the following section Make changes)

# build website after finishing updates
jekyll build

# exit the updating mode
# press control^+C
```
     
### 4. Push the changes to the Github

```
# check the file status: tracked/untracked
git status 

# stage the files ready to be committed
git add . 

# commit the changes locally with message
git commit -m “<description of the change>”  

# push the changes to the remote repo
git push
```