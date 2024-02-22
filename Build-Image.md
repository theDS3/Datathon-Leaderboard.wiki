As part of deploying the service, we create a docker image and push it to [DockerHub](https://hub.docker.com/r/devds3/leaderboard)

The image can be built either locally or via the recommended method of using
[Github Actions](https://github.com/theDS3/Datathon-Leaderboard/actions/workflows/build.yml).
To build it manually, follow the below steps:

1. Create a `requirements.txt` which describes the specific packages used

    ```bash
    PIPENV_DONT_LOAD_ENV=1 pipenv requirements > requirements.txt
    ```

2. Create the Docker Image, provided a specific tag using SemVer.

    ```bash
    docker build -t devds3/leaderboard:$(git rev-parse HEAD) .
    ```

3. Test the Image

4. Push Image to DockerHub

    ```bash
    docker push devds3/leaderboard:$(git rev-parse HEAD)
    ```

5. Delete the `requirements.txt` file

    ```bash
    rm requirements.txt
    ```
