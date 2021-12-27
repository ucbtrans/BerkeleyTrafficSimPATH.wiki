We publish this package by using a python utility called *twine*. If any of these packages aren't installed please pip install them. To publish you must follow these steps:
  - Create an account on [testPyPi](https://test.pypi.org/account/register/)
  - run the `publish.sh` file in the root directory of the package folder (`/sim_package`). To publish a production script, put `./publish.sh "prod"` as the first argument in the script. By default the script will publish to staging and yield instructions on how to pip test the script.. Note that you might have to make the script executable when the repo is cloned (`chmod +x publish.sh`)
  - Some details on what `publish.sh` is automating:
     - build the python package and create/overwrite a `/dist` folder
     - publish the contents of this dist folder to either TestPyPi or production