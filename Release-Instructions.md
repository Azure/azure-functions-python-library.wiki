Release Instructions
====================

Please follow these steps in order to make a release:

[ ] Ensure that buildbots in the dev branch are green.
2. Increase the version field in `azure.functions.__init__.py`.
3. Push the commit with the new version to the `dev` branch.
4. Make a TestPyPi release from the dev branch, **this will be used in azure-functions-worker E2E test**:

   ```shell
   $ rm dist/*
   $ python setup.py sdist bdist_wheel
   $ twine upload --repository-url https://test.pypi.org/legacy/ dist/*
   ```

   [Twine](https://github.com/pypa/twine) is a PyPi upload tool that can be
installed with pip
   
   [Wheel](https://github.com/pypa/wheel) is used for generating bdist_wheel on packaging
   ```shell
   $ pip install twine wheel
   ```

   You may need to setup ~/.pypirc file for your test.pypi credentials. ([Instruction Here](https://packaging.python.org/guides/using-testpypi/))
5. Wait for the azure-functions-worker E2E to run with the new azure-functions library on test.pypi.
  - You can do this by creating a new worker release commit PR (e.g. updating the version field in setup.py).
  - Create a PR against this new version in Python Worker.
  - The E2E test will pick up the latest library change in TestPyPi.

***

6. Push the version update commit to the master branch
7. Tag the latest master branch commit with the version number (e.g. v1.1.0)
8. Create a GitHub release according to the tag with the release note in it.
9. Make an official PyPi release:

   ```shell
   $ rm dist/*
   $ python setup.py sdist bdist_wheel
   $ twine upload dist/*
   ```

***

**Continue releasing the worker**

10. Change the `azure-functions` version in the worker repo and create a PR to the worker dev branch (e.g. [Sample PR](https://github.com/Azure/azure-functions-python-worker/pull/544/files))
11. Ensure that buildbots are green for step 4 (tests are currently coupled between the worker and library repos)