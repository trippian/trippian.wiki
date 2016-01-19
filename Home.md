Welcome to the trippian wiki!

##TODO
* [ ] design logo
* [ ] 


## Add wiki sub-module 

Ref[INCLUDING A GITHUB WIKI IN A REPOSITORY AS A SUBMODULE](http://brendancleary.com/2013/03/08/including-a-github-wiki-in-a-repository-as-a-submodule/)

```bash
git submodule add https://github.com/trippian/trippian.wiki.git docs
# don't have to do the following if it's already intialized 
git commit -m 'chore: add wiki submodule as docs'
git push 
cd docs 
#change files 
cd..
git submodule update 

```
-test
