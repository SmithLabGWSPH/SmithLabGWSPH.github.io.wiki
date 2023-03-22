## Maintenance

The workflow is to update and build the website locally, then push the changes to the Github repository.


### 3. Run the website locally

```
# move (`cd`) to the local repo directory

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
     
### 2. Push the changes to GitHub

```
# check the file status: tracked/untracked
git status 

# stage the files ready to be committed
git add file1 file2 folder3/file3 ...
git add anotherfile and_another_file

# commit the changes locally with message
git commit -m “<description of the change>”  

# push the changes to the remote repo
git push
```