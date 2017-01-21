## 1. The motivation for the version 2 (Framework update and re-design)

* https://github.com/ramr/nodejs-custom-version-openshift
* Actual Nodejs is https://github.com/ramr/nodejs-custom-version-openshift

## 2. Installing Nodejs 6.9.4 on OpenShift 

* rhc app create dev -s -t nodejs # create an OpenShift app "dev" with the nodejs 0.10
* git remote add upstream -m master git://github.com/ramr/nodejs-custom-version-openshift.git
* git pull -s recursive -X theirs upstream master --allow-unrelated-histories
* git commit . -m 'use nodejs 6.9.4'
* git push
* rhc set-env NODE_VERSION_URL=https://semver.io/node/resolve/6.9.4 -a dev
* rhc set-env NPM_VERSION_URL=https://semver.io/npm/resolve/3.10.10 -a dev


After the push is completed, open "http://dev-truckinghub.rhcloud.com/" and it should display a new placeholder page saying "Welcome To OpenShift - <Your Custom Node.Js Version Here>".

Now delete the dev directory, because it's useless from this point on.

## 3. RHC Common Commands

* rhc show-app dev --gears quota
* 

