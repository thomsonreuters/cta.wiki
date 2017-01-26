# How to enable gitlab ci for CTA-OSS project
1.  Add .gitlab-ci.yml to your repository. 
This file will enable pipeline build for every push to gitlab. You can get an example of .gitlab-ci.yml from https://git.sami.int.thomsonreuters.com/compass/cta-app-boilerplate/blob/master/.gitlab-ci.yml 
Every build will run 3 task, you have to prepare package.json for it. 
  * npm run test -> to run a unit test of your repository
  * npm run codecoverage  -> to determine code coverage of your repository
  * npm run lint -> to check styling of your repository

2. Add ssh key data as a Secret Variable in your repository.
Key name is SSH_PRIVATE_KEY and value is an ssh private key. We use it as a key to do npm install.
Example: https://git.sami.int.thomsonreuters.com/compass/cta-app-instancedataservice/variables

3.  Enable runner to your repository
Enable runner named xxx-ctagrun-yy, xxx = regional and yy = machine order. for example is us2o-ctagrun-01. 

