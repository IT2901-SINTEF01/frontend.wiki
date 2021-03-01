On pushes and pull requests, Github Actions will build a production build of the code base, and publish to Github Container Registry. You may use these images to quickly test out the new builds.

You can find the packages [here](https://github.com/orgs/IT2901-SINTEF01/packages?repo_name=frontend).

To run a package, select the label you wish to use (`latest` for latest release, `master` for latest commit on `master`) and run;

```bash
docker run -p 8080:80  ghcr.io/it2901-sintef01/frontend:latest
```