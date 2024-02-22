## Why ?
When we try to use the official Kaggle API to pull data that is required to compute
the Public Leaderboard, we encounter the following
[bug](https://github.com/Kaggle/kaggle-api/issues/513#issuecomment-1874634876).
The custom [wheels](https://github.com/theDS3/Datathon-Leaderboard/tree/main/wheels)
implements the following [change](https://github.com/Kaggle/kaggle-api/pull/514/files#diff-c3a1002ee9fd03076fec2d10f81b0f1307e3ad16821c6915e38a05f213efefdc).


## Wheel Build

If a new version of Kaggle is released, and the above bug has not been fixed,
then follow these steps here to update Kaggle API.

1. To build the wheel, it requires the [build](https://pypi.org/project/build/) package

    ```bash
    pip install --upgrade build
    ```

2. Download the build [files](https://pypi.org/project/kaggle/#files) related to
the latest version of the API

3. Implement the [change](https://github.com/Kaggle/kaggle-api/pull/514/files#diff-c3a1002ee9fd03076fec2d10f81b0f1307e3ad16821c6915e38a05f213efefdc)

4. Build the wheel

    ```bash
    python -m build --wheel
    ```

5. Move the wheel file from `dist` folder to the `wheels` folder inside
[Datathon-Leaderboard/wheels](https://github.com/theDS3/Datathon-Leaderboard/tree/main/wheels)

6. Update `kaggle` in [requirements.txt](https://github.com/theDS3/Datathon-Leaderboard/blob/29fa60133147bd99534644b3ff8807e0c1021ce9/requirements.txt#L19)

    - Update the Raw GitHub Link to the wheel file path **OR**
    - Run the below command with `VERSION_NUMBER` inserted from the wheel file

        ```bash
        sed -i 's/-\([0-9]\.\)\{2\}[0-9]\{1,2\}-/-VERSION_NUMBER-/g' requirements.txt
        ```

7. Merge new changes to `main` branch
