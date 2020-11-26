# Azure Functions Library Release instructions

### Try out the new release pipeline here
https://azfunc.visualstudio.com/Azure%20Functions%20Python/_release?definitionId=5&view=mine&_a=releases
1. Create a new release pipeline
2. Fill in **NewLibraryVersion** parameter, for example, 1.6.3b
3. Deploy each step and go through instructions in manual intervention steps

Please follow these steps in order to make a release:

0. Check the [prerequisites](#prerequisites) listed below and ensure `git flow` is properly setup.
1. Ensure that build bots in the `dev` branch are green. 
2. Create a new release branch - `release/X.Y.Z` and checkout.
    * We use a version of [GitHub flow](https://guides.github.com/introduction/flow/) for release - creating a branch for release.
    * Use command `git flow release start <major>.<minor>.<patch>` to create a new local release branch.
3. Increase the version field in `azure.functions.__init__.py`.
4. Push the commit with the new version to the `release/X.Y.Z` branch.
    * Use command `git flow release publish <major>.<minor>.<patch>` to push the branch into remote repository.
    * If the above command fails (either due to origin not set correctly or unavailable), please use `git push <remote-alias-pointing-to-azure>` to push the release branch to Azure.
5. Make a TestPyPI release from the `release/X.Y.Z` branch, **this will be used in azure-functions-worker E2E test**. Check /Prerequisites/ below:

```shell
rm dist/*
python setup.py sdist bdist_wheel
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```
Verify in the Cheese shoppe: [azure-functions · TestPyPI](https://test.pypi.org/project/azure-functions/)

6. Start a new run from the dev branch of the [azure-functions-python-worker](https://github.com/Azure/azure-functions-python-worker) - [Using the Run Pipelines option and choosing the dev branch](https://azfunc.visualstudio.com/Azure%20Functions%20Python/_build?definitionId=3&_a=summary). This will run the E2E pipeline with the new Test version of the python library, as defined in the [linux_devops_build.sh](https://github.com/Azure/azure-functions-python-worker/blob/dev/.ci/linux_devops_build.sh) file.
	* Wait for the [azure-functions-python-worker](https://github.com/Azure/azure-functions-python-worker) E2E to run with the new azure-functions library on test.pypi.
	* Once **green** - proceed.
	* If **red**, then add the hotfix in the release branch, publish the new wheel, and test again.

Verify the release in the Cheese shoppe: [azure-functions · PyPI](https://pypi.org/project/azure-functions/)

7. Tag the `release/X.Y.Z` commit when making a GitHub release (e.g. 1.1.0) and merge the `release/X.Y.Z` back to `master` and `dev` branches.
    * This can be simplified by `git flow release finish <major>.<minor>.<patch>`
        * back merge **dev**
        * forward **master**
        * create a new `<major>.<minor>.<patch>` tag

8. Remember to push update the latest **dev**, **master**, and upload the **tag** to the remote repository.
9. In the [release page](https://github.com/Azure/azure-functions-python-library/releases), once you push the new tag, you should see it.
10. Make an official PyPi release:

```shell
rm dist/*
python setup.py sdist bdist_wheel
twine upload dist/*
```

#### Continue releasing the worker

11. Create a new release/X.Y.Z branch in the [azure-functions-python-worker](https://github.com/Azure/azure-functions-python-worker) repo.
12. Change the `azure-functions` version in the worker repo and create a PR to the worker dev branch (e.g. [Sample PR](https://github.com/Azure/azure-functions-python-worker/pull/544/files)) - This changes the production version used in the worker.
13. Ensure that build bots are green for step 4 (tests are currently coupled between the worker and library repos).

***
### Prerequisites:
* [Twine](https://github.com/pypa/twine) is a PyPi upload tool that can be installed with pip.
* [Wheel](https://github.com/pypa/wheel) is used for generating `bdist_wheel` on packaging.

```shell
pip install twine wheel
```
* You may need to set up the `~/.pypirc` file for your test.pypi credentials.([Instructions here](https://packaging.python.org/guides/using-testpypi/))
* Git flow setup `git flow init`
```
production release => master
next release => dev
feature prefix => <alias>/
bugfix prefix => bugfix/
release prefix => release/
hotfix prefix => hotfix/
support prefix => support/
version tag prefix => ''
```