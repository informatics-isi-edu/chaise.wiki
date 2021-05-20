In this document we're assuming that all the accounts listed in [Dev onboarding](https://github.com/informatics-isi-edu/chaise/wiki/Dev-Onboarding) are created and working.

## Deployments

To install Deriva, you can technically clone all the server and client components on your local machine and then direct Apache (or any other HTTP servers) to serve them for you. But that would require a lot of configurations. To make things simpler, we're always going to install client stack on a deployment that already has all the server components that we need. Each deployment typically has the following three different virtual machines:

- **dev**: Used solely for testing purposes. The data on this machine is usually a clone of real data on the deployment, but can be modified for test purposes. All the software on dev servers are updated hourly (in same cases daily) based on the `master` branch.
- **production**: The actual production machine where the real data is stored and users interact with. You should not (and most probably cannot) modify data on production servers. Unless specifically asked, you will never work directly on production.
- **staging**: This machine is used for a transition from dev to production. Before deploying all the updated software to production, staging will get updated and manually tested. The same as production, unless specifically asked, you will never work directly on this types of machines.


While working on different features, you might have to work with different deployments. In the following, we will explain some of the more common ones:

1. isrd-dev (https://dev.isrd.isi.edu/): This server has been created only for test purposes so it only has the dev machine. You should have admin access to the database. Which means you can create any catalogs that you might want. This will allow us to run our automated tests on this server.

2. rbk-dev (https://dev.rebuildingakidney.org/): The dev server of rebuildingakidney (RBK.) Some deriva webapps are designed based on the data hosted in this deployment. You don't have all the admin access in this server, so you cannot run automated tests on it. But you should be able to deploy your code and access/manipulate data if you want to.

3. facebase-dev (https://dev.facebase.org/): The dev server of facebase (fb.) You most probably won't directly use this deployment. We usually use this deployment to double check features.


## Installing Chaise and ERMrestJS

[Chaise](https://github.com/informatics-isi-edu/chaise/blob/master/docs/user-docs/installation.md) and [ERMrestJS](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/installation.md) have installation instructions. But to just make it easier, we will explain how you can install them step by step:

0. Make sure [Node.js](https://nodejs.org/en/) is installed on your machine. I recommend installing it with [nvm](https://github.com/nvm-sh/nvm) which allows you to switch between different versions easily.

1. Make sure your VPN is connected. To be able to talk to servers you need to be in the ISI network.

2. Make sure your public key is attached to your local ssh profile, and it's the same key that you shared with us. 

3. Try connecting to server with ssh. When you do `ssh dev.isrd.isi.edu` it will implicitly use your current username that you have in your local machine. If your local username is not the same as the one on server, you need to explicitly specify it so `ssh USERNAME@dev.isrd.isi.edu`

4. Clone the repositories:
    ```sh
    git clone git@github.com:informatics-isi-edu/ermrestjs.git
    git clone git@github.com:informatics-isi-edu/chaise.git
    ```

5. Make sure the environment variables are properly set. The following is how I'm setting them up:
   ```sh
   ISI_SERVER=dev.isrd.isi.edu
   ISI_USERNAME=ashafaei
   CHAISE_FOLDER=chaise
   ERMRESTJS_FOLDER=ermrestjs
   
   export WEB_URL_ROOT=/~${ISI_USERNAME}/
   export WEB_INSTALL_ROOT=${ISI_USERNAME}@${ISI_SERVER}:public_html/
   export ERMRESTJS_REL_PATH=${ERMRESTJS_FOLDER}/
   export CHAISE_REL_PATH=${CHAISE_FOLDER}/
   ```
   I'm not entirely sure how you can do this in windows but [this](https://www.architectryan.com/2018/08/31/how-to-change-environment-variables-on-windows-10/) looks like a good tutorial. In unix systems, you need to add those loines (using your own username) to you to the shell environment that you’re using for your terminal. You can achieve this by simply copying the lines to your terminal and pressing enter. But as soon as you close your current terminal these values will be wiped out. To make sure this is applied to all of your terminal profiles you can use `.bashrc`. By adding those lines to your `~/.bashrc` file, any new instance of your bash shell will define those variables.

6. Use `echo` command to make sure these variables are correct, so
   
   ```sh
   echo $WEB_URL_ROOT
   echo $WEB_INSTALL_ROOT
   echo $ERMRESTJS_REL_PATH
   echo $CHAISE_REL_PATH
   ```
  This should print the values that you defined and not `/var/www/html` paths.

7. Install Chaise and ERMrsetJS:
   
   ```
   cd chaise
   make install
   cd ../ermrestjs
   make install
   ```
   If your `make install` was successful, you should not see any errors and in the end you should get a message like the following:
   
   ```
   sent 35468 bytes  received 9374 bytes  29894.67 bytes/sec
   total size is 62815006  speedup is 1400.81.
   ```
   This means that the code was successfully transferred to the given address.

8. Access Chaise using `https://dev.isrd.isi.edu/~USERNAME/chaise/recordset/#1/isa:dataset` where USERNAME is your username on that server.
   - If you see a forbidden error let us know, that means permission is not properly set for your user directory.

9. If you can see Chaise properly, that means the installation was successful. If you make any changes to your local ERMrestJS or Chaise, you have to run `make install` to depoly them to the server and see the changes. Feel free to try this out.

## Installing deriva-webapps

[Deriva-webapps](https://github.com/informatics-isi-edu/deriva-webapps/) are designed to work with a specific deployment, or based on a specific configuration. So for installing these apps, we're going to use `dev.rebuildingakidney.org` server:

1. Make sure you can ssh to `dev.rebuildingakidney.org`.

2. Follow the previous steps to install Chaise and ERMrestJS on `dev.rebuildingakidney.org`.

2. Clone the repository:
   ```
   git clone git@github.com:informatics-isi-edu/deriva-webapps.git
   ```

3.  Make sure the environment variables are properly set. The following is how I'm setting them up:
  
  ```
  export WEBAPPSDIR={ISI_USERNAME}@${SERVER}:public_html/deriva-webapps
  ```

4. Run `make install`

5. deriva-webapps won't work out of the box and you need to define a configuration file for them. To make this simpler, we're just going to copy the config files that are installed in the root directory, so
  ```
  ssh dev.rebuildingakidney.org
  cp /var/www/html/deriva-webapps/plot/plot-config.js ~/public_html/deriva-webapps/plot/plot-config.js
  ```

6. Access the app by navigating to `https://dev.rebuildingakidney.org/~USERNAME/deriva-webapps/plot/?config=rbk-todate-bar` where USERNAME is your username.


## Running ERMrestJS and Chaise tests

You can find the same information that I'm about to add here in [ERMrestJS unit testing doc](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/dev-docs/unit-test.md) and [Chaise e2e doc](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/e2e-test.md). 

1. To run test cases in ERMrestJS and Chaise, you need [ermrestdatautils](https://github.com/informatics-isi-edu/ermrestdatautils). This component is used for creating test data. So clone it:

     ```
     git clone git@github.com:informatics-isi-edu/ErmrestDataUtils.git
     ```

2. Make sure node dependencies in `ermrestdatautils` are installed

    ```
    cd ErmrestDataUtils
    npm install
    ```

3. You can only run test cases on isrd-dev, so make sure Chaise and ERMrestJS are properly installed on that server.

4. There are a few other environment variables that you need to define for test cases. This is how I'm defining them:

    ```sh
    ISI_SERVER=dev.isrd.isi.edu
    ISI_USERNAME=ashafaei
    CHAISE_FOLDER=chaise
  
    export REMOTE_CHAISE_DIR_PATH=${ISI_USERNAME}@${ISI_SERVER}:public_html/${CHAISE_FOLDER}
    export CHAISE_BASE_URL=https://${ISI_SERVER}/~{ISI_USERNAME}/${CHAISE_FOLDER}
    export ERMREST_URL=https://${ISI_SERVER}/ermrest
    export AUTH_COOKIE="webauthn=YOUR_COOKIE;"
    export RESTRICTED_AUTH_COOKIE='webauthn=YOUR_SECOND_COOKIE;'
    ```
    - `AUTH_COOKIE` should be the value of `webauthn` cookie of your main user account in isrd-dev. Navigate to [a chaise page in isrd-dev](https://dev.isrd.isi.edu/chaise/recordset/#1/isa:dataset), make sure you're logged in and grab your cookie value.
    - `RESTRICTED_AUTH_COOKIE` is the cookie of a secondary user. Navigate to a chaise page, login with a secondary account (you can do this in an incognito window), and grab its cookie.

5. Make sure all the environment variables are correct.

6. Make sure all the node dependencies are installed in Chaise and ERMrestJS. During installation we're only installing "production" dependencies, so 

    ```sh
    cd chaise
    npm install
    cd ../ermrestjs
    npm install
    ```

7. Run test cases 
    ```
    cd ermrestjs
    make test
    cd chaise
    make test
    ```
    (Just make sure you can run test cases. I suggest killing the `make test` process for Chaise after you made sure it can run the tests. It's lengthy and you just want to make sure that you can actually run it, not that every test case is passing.)

