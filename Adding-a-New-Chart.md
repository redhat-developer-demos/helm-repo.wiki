## Prepare Pull Request

To add a new chart, do the following in the root directory of the repo, and open a PR:
* Fork the [https://github.com/redhat-developer-demos/helm-repo](https://github.com/redhat-developer-demos/helm-repo) repo
* Add a chart directory to `stable/` and place the relevant chart files there
* Generate the tar by doing a `helm package stable/somechart`
* Move the generated .tgz file to `/charts` by doing a `mv somechart-0.1.0.tgz charts/`
* Re-generate the index.yaml file `helm repo index . --url https://redhat-developer-demos.github.io/helm-repo/`
* Create a PR from your fork to the [helm-repo](https://github.com/redhat-developer-demos/helm-repo)'s `main` branch

## Image Criteria

| Description | Status |
|---|---|
|Container image is scanned and verified by Red Hat|Preferred|
|Container image does not run as root|Preferred|
|Container image includes appropriate license file|Required|

## Chart Criteria

| Description | Status |
|---|---|
|Chart is compatible with Helm 3|Required|
|Chart is compatible with latest OpenShift|Preferred|
|Chart includes a `README.md` at the root of the chart|Required|
|Chart is actively maintained|Required|
|Chart must pass helm lint without errors|Required|
|Chart `README.md` includes descriptions of the chart and its configurations|Required|
|Chart `README.md` includes prerequisites for installing the chart, if there are any|Required|
|Chart `README.md` includes pull secret instructions if images are pulled from private registries|Required|
|Chart archive is placed under the `charts` folder|Required|
|Chart can be installed without cluster admin privileges|Recommended|