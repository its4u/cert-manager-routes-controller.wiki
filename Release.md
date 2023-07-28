## How to release

To release a new version of `cert-manager-routes-controller`, submit a PR with the [VERSION](https://github.com/its4u/cert-manager-routes-controller/blob/main/VERSION) file updated. 

**The version has to be in the [SemVer](https://semver.org/) format**.

## Release workflow

On release, a GitHub Action will be run to automatically create a new release. These are the steps that will be taken by the workflow to successfully publish a new release: 

1. Update the version in the code
2. Format the code
3. Build the Docker image
4. Push the image to [ghcr.io](https://ghcr.io)
5. Create and publish the helm chart release
6. Push the updated code
