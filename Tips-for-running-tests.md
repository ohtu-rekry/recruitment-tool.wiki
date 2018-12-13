The best way to run tests locally is to run them inside active Docker containers. This way the environment for the tests is not dependent on the computer they are run on.

Firstly, the application should be up and running.

Then find the container you want to run tests in:
```
docker ps
```
This will produce a list of running containers. 

Then start an interactive shell session in the container of your choice. Replace `$containerId$` with the correct ID, or as many of the first characters that are needed to identify it from the other running containers.
```
docker exec -it $containerId$ sh
```
After this, you can run `npm test` normally to run all tests.