This document assumes that all the accounts listed in [Dev onboarding](https://github.com/informatics-isi-edu/chaise/wiki/Dev-Onboarding) are created and working.

## Table of contents
- [Deployments](#deployments)
- [Installing Chaise and ERMrestJS](#installing-chaise-and-ermrestjs)
- [Installing deriva-webapps](#installing-deriva-webapps)
- [Installing deriva-webapps `angularjs` branch](#installing-deriva-webapps-angularjs-branch)
- [Installing openseadragon-viewer](#installing-openseadragon-viewer)
- [Running ERMrestJS tests](#running-ermrestjs-tests)
- [Running Chaise tests](#running-chaise-tests)
- [Creating test catalogs](#creating-test-catalogs-and-data)

## Deployments

To install Deriva, you can technically clone all the server and client components on your local machine and then direct Apache (or any other HTTP servers) to serve them for you. But that would require a lot of configurations. To simplify things, we're always going to install the client stack on a deployment that already has all the server components we need. Each deployment typically has the following three different virtual machines:

- **dev**: Used solely for testing purposes. The data on this machine is usually a clone of production-level data on the deployment but can be modified for test purposes. All the software on dev servers is updated hourly (in some cases daily) based on the `master` branch.
- **production**: The actual production machine where the production-level data is stored. You should not (and most probably cannot) modify data on production servers. Unless specifically asked, you will never work directly on production.
- **staging**: This machine is used to transition from dev to production. Before deploying all the updated software to production, staging will get updated and manually tested. The same as production, you will never work directly on these machines unless specifically asked.


While working on different features, you might have to work with different deployments. In the following, we will explain some of the more common ones:

1. derivacloud-dev (https://dev.derivacloud.org/): This server has been created only for test purposes, so it only has the dev machine. You should have admin access to the database which means you can create any catalogs that you might want. This will allow us to run our automated tests on this server.

2. rbk-dev/gudmap-dev (https://dev.rebuildingakidney.org/ or https://dev.gudmap.org/): The dev server of rebuildingakidney (RBK). You don't have all the admin access to this server, so you cannot run automated tests on it. But you should be able to deploy your code and access/manipulate data if you want to. Some deriva webapps are designed based on the data hosted in this deployment. gudmap.org and rebuildingakidney.org are alias of each other, so you can use either addresses. The only difference between the two is how apache is serving the static content which doesn't affect your user directory.

3. atlas-dev (https://dev.atlas-d2k.org/):  ATLAS-D2K is the new version of GUDMAP project. You most probably won't need to use this server at all, but at some point we might ask you to specifically test some features here.

4. facebase-dev (https://dev.facebase.org/): The dev server of facebase. The existing matrix webapp is only used in this deployment.


## Installing Chaise and ERMrestJS

In this section, I will go through the installation process step by step. If you want more information, please refer to [Chaise](https://github.com/informatics-isi-edu/chaise/blob/master/docs/user-docs/installation.md) and [ERMrestJS](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/installation.md) installation guides.

<!-- Since we're gradually migrating, some applications are still using AngularJS. That's why the installation must take care of the two bundling methods.
  - AngularJS apps are bundled manually based on the listed dependencies in the `Makefile`, and proper `index.html` files are created in the app folders. In the end, we're copying all the folders to the production.
  - React bundles are handled using Webpack. Webpack will generate all the necessary files under `dist`, and we're only copying those folders to the production.
 -->

1. Ensure [Node.js](https://nodejs.org/en/) is installed on your machine. I recommend installing it with [nvm](https://github.com/nvm-sh/nvm), allowing you to switch between different versions easily.

2. Make sure your VPN is connected. To talk to servers, you need to be in the ISI network.

3. Make sure your public key is attached to your local ssh profile, and it's the same key you shared with us.

4. Try connecting to the server with ssh. When you do `ssh dev.derivacloud.org`, it will implicitly use your current username in your local machine. If your local username is not the same as the one on the server, you need to specify it explicitly by doing `ssh USERNAME@dev.derivacloud.org`
    - If it's asking for a password, it cannot authenticate you. So either you're not using the same ssh key that you shared with us, or we didn't properly set up your account.
    - If you're getting any errors, please let us know.

5. If this is the first time that you logged into this server, you should create your own `public_html` folder after `ssh`ing to the server:
    ```sh
    mkdir public_html
    ```
    - If this folder already exists, remove it (`rm -rf public_html`) and then create a new one. This way you'll ensure the permissions are properly set.
    - After creating this folder, to make sure everything is working properly, navigate to `https://dev.derivacloud.org/~USERNAME/`. You should not see any "forbidden" or "not found" errors. If you do, please let us know.

6. After making sure you can `ssh`, log out of the server. As we mentioned before, you will install the modules from your local machine.

7. In your local machine, clone the repositories:
    ```sh
    git clone git@github.com:informatics-isi-edu/ermrestjs.git
    git clone git@github.com:informatics-isi-edu/chaise.git
    ```

8. Make sure the environment variables are properly set. The following is how I'm setting them up:
   ```sh
   ISI_SERVER=dev.derivacloud.org
   ISI_USERNAME=ashafaei
   CHAISE_FOLDER=chaise
   ERMRESTJS_FOLDER=ermrestjs
   OSD_VIEWER_FOLDER=openseadragon-viewer

   export WEB_URL_ROOT=/~${ISI_USERNAME}/
   export WEB_INSTALL_ROOT=${ISI_USERNAME}@${ISI_SERVER}:public_html/
   export ERMRESTJS_REL_PATH=${ERMRESTJS_FOLDER}/
   export CHAISE_REL_PATH=${CHAISE_FOLDER}/
   export OSD_VIEWER_REL_PATH=${OSD_VIEWER_FOLDER}/
   ```
   I'm not entirely sure how you can do this in windows, but [this](https://www.architectryan.com/2018/08/31/how-to-change-environment-variables-on-windows-10/) looks like a good tutorial. In Unix systems, you need to add those lines (using your own username) to the shell environment you’re using for your terminal. You can copy the lines to your terminal and press enter. But as soon as you close your current terminal, these values will be wiped out. To make sure this is applied to all of your terminal profiles, you can use `.bashrc`. By adding those lines to your `~/.bashrc` file, any new instance of your bash shell will define those variables.

9. Use `echo` command to make sure these variables are correct, so

   ```sh
   echo $WEB_URL_ROOT
   echo $WEB_INSTALL_ROOT
   echo $ERMRESTJS_REL_PATH
   echo $CHAISE_REL_PATH
   echo $OSD_VIEWER_REL_PATH
   ```
    This should print the defined values and not `/var/www/html` paths.

10. Build and deploy ERMrestJS:

     ```sh
     cd ermrestjs
     make dist
     make deploy
     ```
     If your `make deploy` was successful, you should not see any errors, and in the end, you should get a message like the following:

     ```
     sent 167 bytes  received 20 bytes  124.67 bytes/sec
     total size is 2656896  speedup is 14208.00
     ```
     This means that the code was successfully transferred to the given address.

     - On Windows, you might see an error that says `The system cannot find the file specified.`. This is most probably due to the fact that `rsync` is not recognized by your environment. [This tutorial](https://prasaz.medium.com/add-rsync-to-windows-git-bash-f42736bae1b3) might help you resolve this issue.

11. While you can build Chaise with the same `make dist` command as ERMrestJS, it will always reinstall npm packages. While developing features, I would like to skip this step. That's why I directly install the dependencies and then use an alternative command to skip the reinstallation of npm packages. So run the following to install all the Chaise dependencies:
    ```sh
    cd ../chaise
    make npm-install-all-modules
    ```
    - On Windows, you might get an error with `'node' is not recognized as an internal or external command,` message. This indicates that nodejs executable was not in PATH. [This tutorial](https://love2dev.com/blog/node-is-not-recognized-as-an-internal-or-external-command/) explains how you can add solve this.

12. (optional) Properly define `NODE_ENV` depending on whether you want to install in "development" mode or "production":

    ```sh
    export NODE_ENV="production"
    ```
    - Use "production" mode by default. Use "development" mode only when you want to debug.
    - If this environment variable is not defined, Chaise will use "production" mode by default.

13. Build and deploy Chaise:

      ```
      make dist-wo-deps
      make deploy
      ```
      If your `make deploy` was successful, you should not see any errors, and in the end, you should get a message like the following:

     ```
     sent 167 bytes  received 20 bytes  124.67 bytes/sec
     total size is 2656896  speedup is 14208.00
     ```
     This means that the code was successfully transferred to the given address.

14. Access Chaise using `https://dev.derivacloud.org/~USERNAME/chaise/recordset/#1/isa:dataset` where USERNAME is your username on that server.
     - If you see a forbidden error let us know, that means permission is not properly set for your user directory.

15. If you can see Chaise properly, the installation was successful. If you make any changes to your local ERMrestJS or Chaise, you have to run `make dist && make deploy` to deploy them to the server and see the changes. Feel free to try this out.
    - Make sure to run `make lint` before pushing any changes to ensure your code doesn't have any issues.

16. You might have noticed that some elements in your user directory look different. This is because of `chaise-config.js`. You can find more information about this file [here](https://github.com/informatics-isi-edu/chaise/blob/master/docs/user-docs/chaise-config.md). To make sure you're using the same chaise-config as the deployment, you can just `ssh` to the server and copy it into your user directory:
     ```sh
     ssh USERNAME@dev.derivacloud.org
     cp /var/www/html/chaise/chaise-config.js ~/public_html/chaise/chaise-config.js
     ```

## Installing deriva-webapps

Just like Chaise, the deriva-webapps is going to install both React and non-React apps. Please refer to [installation guide](https://github.com/informatics-isi-edu/deriva-webapps/blob/master/docs/user-docs/installation.md) for more information. The following is how I recommend going about this:

1. Make sure you can ssh to `dev.gudmap.org`.

2. If the `public_html` folder is missing under your home directory on this server, create it by running the following command:
    ```sh
    mkdir public_html
    ```

3. Follow the previous steps to install Chaise and ERMrestJS on `dev.gudmap.org`.
    - You need to change `ISI_SERVER` variable to point to this server, so `ISI_SERVER=dev.gudmap.org`.

4. Clone the repository and go to the appropriate branch (in this example I'm assuming you're working on heatmap):
   ```sh
   git clone git@github.com:informatics-isi-edu/deriva-webapps.git
   cd deriva-webapps
   git checkout react-heatmap
   ```

5. Make sure the environment variables are properly set. We're using the same convention in ermrestjs/chaise here. The following is how I'm setting them up:

    ```sh
    WEBAPPS_FOLDER=deriva-webapps

    export WEBAPPS_REL_PATH=${WEBAPPS_FOLDER}/
    ```

6. Same as Chaise, install the dependencies separately:
    ```sh
    make npm-install-all-modules
    ```

7. (optional) Properly define `NODE_ENV` depending on whether you want to install in "development" mode or "production":

    ```sh
    export NODE_ENV="production"
    ```
    - Use "production" mode by default. Use "development" mode only when you want to debug.
    - If this environment variable is not defined, it will use "production" mode by default.

8. Build the apps:
    ```sh
    make dist-wo-deps
    ```

9. This repository is a collection of apps. So you can choose to deploy all of them or only a specific app. Run the following to deploy all the apps:
   ```sh
   make deploy
   ```

    Or if you want to deploy a specific app (let's say `heatmap`):

   ```sh
   make deploy-heatmap
   ```
    If your deploy command was successful, you should not see any errors, and in the end, you should get a message like the following:

   ```
   sent 167 bytes  received 20 bytes  124.67 bytes/sec
   total size is 2656896  speedup is 14208.00
   ```
   This means that the code was successfully transferred to the given address.

10. deriva-webapps won't work out of the box, and you need to define a configuration file for them. You have two options for this:
    1.  ssh to the server and copy the existing config file in the deployment to your user directory:
      ```sh
      ssh dev.gudmap.org
      cp /var/www/html/deriva-webapps/heatmap/heatmap-config.js ~/public_html/deriva-webapps/config/heatmap-config.js
      ```
       Pay attention to how the location of config files are different. In the old implementation, each config was in separate folder. But in the new implementation we want al the config files to be inside the `config` folder.

    2. Instead of manually changing the config file, you can use a different deploy command that will also copy the local `heatmap-config.js` file. To do so, in step 9, you could do the following command instead:
      ```sh
      make deploy-heatmap-w-config
      ```

11. 10. Access the app by navigating to `https://dev.gudmap.org/~USERNAME/deriva-webapps/APPNAME` where USERNAME is your username and APPNAME is the app name.

12. If you make any changes to your local deriva-webapps, you have to run both build and deploy commands. You can do this in one command like the following: `make dist-wo-deps && make deploy-heatmap`.
    - Make sure to run `make lint` before pushing any changes to ensure your code doesn't have any issues.

## Installing deriva-webapps `angularjs` branch

[Deriva-webapps](https://github.com/informatics-isi-edu/deriva-webapps/) are designed to work with a specific deployment or based on a specific configuration. So for installing these apps, we're going to use `dev.gudmap.org` server:

1. Make sure you can ssh to `dev.gudmap.org`.

2. Follow the previous steps to install Chaise and ERMrestJS on `dev.gudmap.org`.
    - You need to change `ISI_SERVER` variable to point to this server, so `ISI_SERVER=dev.gudmap.org`.

2. Clone the repository:
   ```sh
   git clone git@github.com:informatics-isi-edu/deriva-webapps.git
   ```

3. Make sure the environment variables are properly set. We're using the same convention in ermrestjs/chaise here. The following is how I'm setting them up:

    ```sh
    WEBAPPS_FOLDER=deriva-webapps

    export WEBAPPS_REL_PATH=${WEBAPPS_FOLDER}/
    ```

4. Deploy by running `make deploy`

5. deriva-webapps won't work out of the box, and you need to define a configuration file for them. To make this simpler, we're just going to copy the config files that are installed in the root directory, so
    ```sh
    ssh dev.gudmap.org
    cp /var/www/html/deriva-webapps/plot/plot-config.js ~/public_html/deriva-webapps/plot/plot-config.js
    ```

    Note:
     - To simplify this process, you can also do `make deploy-w-config` in step 4. By doing so, the config files in your local directory will also be copied to the server.

6. Access the app by navigating to `https://dev.gudmap.org/~USERNAME/deriva-webapps/plot/?config=rbk-todate-bar` where USERNAME is your username.

## Installing openseadragon-viewer

[openseadragon-viewer](https://github.com/informatics-isi-edu/openseadragon-viewer) is used by the chaise's viewer app. You can find more information about how viewer app works in [here](https://github.com/informatics-isi-edu/chaise/blob/master/docs/viewer/viewer-app.md). Currently, only ATLAS-D2K and facebase have the required models to support the viewer app. For development purposes, let's just focus on `dev.atlas-d2k.org` server:

1. Make sure you can ssh to `dev.atlas-d2k.org`.

2. Follow the previous steps to install Chaise and ERMrestJS on `dev.atlas-d2k.org`.

3. Clone the repository:
   ```sh
   git clone git@github.com:informatics-isi-edu/openseadragon-viewer.git
   ```
4. Make sure the environment variables are properly set. We're using the same convention in ermrsetjs/chaise here. The following is how I'm setting them up (These variables are already defined as part of Chaise installation. So if you're using `bashrc` you don't need to define them again):
    ```sh
    OSD_VIEWER_FOLDER=openseadragon-viewer

    export WEB_INSTALL_ROOT=${ISI_USERNAME}@${ISI_SERVER}:public_html/
    export OSD_VIEWER_REL_PATH=${OSD_VIEWER_FOLDER}/
    ```

5. viewer app won't work out of the box and requires configuration. The ATLAS-D2K-specific config file is already defined under `/var/www/` location, so let's copy it into your user directory. You can find more information about this file [here](https://github.com/informatics-isi-edu/chaise/blob/master/docs/viewer/viewer-config.md):

    ```sh
    ssh dev.atlas-d2k.org
    cp /var/www/html/chaise/viewer/viewer-config.js ~/public_html/chaise/config/viewer-config.js
    ```
6. Now that the installation is done, you need to find an image with which you can test it. For example: `https://dev.atlas-d2k.org/~USERNAME/chaise/viewer/#2/Gene_Expression:Image/id=16-ZHTP?waterMark=gudmap.org&meterScaleInPixels=4554686` where USERNAME is your username on that server.


## Running ERMRestJS tests

You can find the same information that I'm about to add here in [Chaise e2e doc](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/e2e-test.md).

1. You can only run test cases on derivacloud-dev, so make sure Chaise and ERMrestJS are properly installed on that server.

2. You need to define a few other environment variables for test cases. This is how I'm defining them:

    ```sh
    ISI_SERVER=dev.derivacloud.org
    ISI_USERNAME=ashafaei

    export ERMREST_URL=https://${ISI_SERVER}/ermrest
    export AUTH_COOKIE="webauthn=YOUR_COOKIE;"
    export RESTRICTED_AUTH_COOKIE='webauthn=YOUR_SECOND_COOKIE;'
    ```
    - `AUTH_COOKIE` should be the value of `webauthn` cookie of your primary user account in derivacloud-dev. Navigate to [a chaise page in derivacloud-dev](https://dev.derivacloud.org/chaise/recordset/#1/isa:dataset), make sure you're logged in, and grab your cookie value.
    - `RESTRICTED_AUTH_COOKIE` is the cookie of a secondary user. Please navigate to a chaise page, log in with a secondary account (you can do this in an incognito window), and grab its cookie. Feel free to use any email for this account. You don't need to share this account with us.

3. Make sure all the environment variables are correct.

4. Make sure all the node dependencies are installed. During installation, we're only installing "production" dependencies, so go to the folder that you've cloned ermrestjs and run the following command

    ```sh
    make deps-test
    ```

5. Run test cases
    ```
    make test
    ```
    (Just make sure you can run test cases. I suggest killing the `make test` process for Chaise after you make sure it can run the tests. It's lengthy, and you just want to ensure that you can run it, not that every test case is passing.)

## Running Chaise tests

You can find the same information that I'm about to add here in [Chaise e2e doc](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/e2e-test.md).

1. You can only run test cases on derivacloud-dev, so make sure Chaise and ERMrestJS are properly installed on that server.

2. You need to define a few other environment variables for test cases. This is how I'm defining them:

    ```sh
    ISI_SERVER=dev.derivacloud.org
    ISI_USERNAME=ashafaei
    CHAISE_FOLDER=chaise

    export REMOTE_CHAISE_DIR_PATH=${ISI_USERNAME}@${ISI_SERVER}:public_html/${CHAISE_FOLDER}
    export CHAISE_BASE_URL=https://${ISI_SERVER}/~${ISI_USERNAME}/${CHAISE_FOLDER}
    export ERMREST_URL=https://${ISI_SERVER}/ermrest
    export AUTH_COOKIE="webauthn=YOUR_COOKIE;"
    export RESTRICTED_AUTH_COOKIE='webauthn=YOUR_SECOND_COOKIE;'
    ```
    - `AUTH_COOKIE` should be the value of `webauthn` cookie of your primary user account in derivacloud-dev. Navigate to [a chaise page in derivacloud-dev](https://dev.derivacloud.org/chaise/recordset/#1/isa:dataset), make sure you're logged in, and grab your cookie value.
    - `RESTRICTED_AUTH_COOKIE` is the cookie of a secondary user. Please navigate to a chaise page, log in with a secondary account (you can do this in an incognito window), and grab its cookie. Feel free to use any email for this account. You don't need to share this account with us.

3. Make sure all the environment variables are correct.

4. Make sure all the node dependencies are installed in Chaise and ERMrestJS. During installation, we're only installing "production" dependencies, so

    ```sh
    cd chaise
    make deps-test
    ```
    Notes:
     - `make deps-test` in Chaise will install the latest Chrome webdriver and this installation is fragile and might throw an error. If that's the case, run `make update-webdriver` and make sure it's not throwing any errors.

5. Run test cases
    ```
    cd chaise
    make test
    ```
    (Just make sure you can run test cases. I suggest killing the `make test` process for Chaise after you make sure it can run the tests. It's lengthy, and you just want to ensure that you can run it, not that every test case is passing.)
    - Instead of `make test` you could also,
      - Run individual configs: `node_modules/.bin/protractor test/e2e/specs/search/data-independent/protractor.conf.js`
      - Run alternative make targets to run specific tests: `make testrecordadd`


## Creating test catalogs and data


In our test frameworks, we're using [ermrestdatautils](https://github.com/informatics-isi-edu/ermrestdatautils) to create test data. This repository can also directly be used to create new catalogs or change the existing ones. Under this repository's `testScripts` folder, we've added some scripts that will create sample catalogs.

1. You can only create new catalogs on derivacloud-dev, so make sure Chaise and ERMrestJS are properly installed on that server.

2. Clone the `ermrestdatautils` repository and install its dependencies:

    ```sh
    git clone git@github.com:informatics-isi-edu/ErmrestDataUtils.git
    cd ErmrestDataUtils
    npm clean-install
    ```

3. Most of the scripts rely on two environment variables, so first define them if you already haven't:

    ```sh
    ISI_SERVER=dev.derivacloud.org
    ISI_USERNAME=ashafaei
    CHAISE_FOLDER=chaise

    export ERMREST_URL=https://${ISI_SERVER}/ermrest
    export AUTH_COOKIE="webauthn=YOUR_COOKIE;"
    ```

4. Go to the `testScripts` and run any of your preferred scripts. In this example, we're going to run `createFaceting`:

    ```sh
    cd testScripts
    node createFaceting
    ```

5. While doing its job, it will print multiple messages. If everything was successful, you shouldn't see any message that looks like an error, and it should print the catalog ID for you. Each script will create a different schema and tables. You can find the schema and table names in the schema document. And with that, you can navigate to the following page to see the newly created table:
    ```
    https://dev.derivacloud.org/chaise/recordset/#CATALOG_ID/SCHEMA_NAME:TABLE_NAME
    ```
   - For instance, in `createFaceting.js`, you can see that the schema is in the `schema/faceting.json` location. This file shows that the schema name is `faceting` and one of the tables is called `main`. So the URL would be `https://dev.derivacloud.org/chaise/recordset/#CATALOG_ID/faceting:main` (replace the `CATALOG_ID` with the id of your catalog).


6. The catalogs you create will be removed automatically after some time. You can manually remove your catalogs using the `demo/tearDemo.js` script. For example, to remove a catalog with id `79791`, you should run `node demo/tearDemo.js 79791`.

