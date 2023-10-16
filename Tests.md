Tests
-----------------

Smoke tests
-----------------
-----------------

The workflow of smoke tests is desribed in [./github/workflows/smoke_test.yml][smoke-workflow].
This workflow provides installation of requirements and executing smoke tests
for the benchmark and the accuracy checker. All requirements are represented in `requirements.txt`
and `requirements_frameworks.txt` placed in the root directory of the repository.

If you integrate new inference framework it's required to add the framework Python package
to the `requirements_frameworks.txt` file and the parameters of the new test into the
[test/smoke_test/smoke_config.xml][smoke-config] similiar to other frameworks (the set of the test
parameters depends on your implementation).


<!-- LINKS -->
[smoke-workflow]: https://github.com/itlab-vision/dl-benchmark/blob/master/.github/workflows/smoke_test.yml
[smoke-config]: https://github.com/itlab-vision/dl-benchmark/blob/master/test/smoke_test/smoke_config.xml

