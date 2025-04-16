The build status of the current `main` branch, according to our [Continuous Integration](https://github.com/v4l2loopback/v4l2loopback/actions/workflows/kmod-compatibility-checks.yml?query=branch%3Amain)-action:

![v4l2loopback builds with multiple kernels](../build-state.svg)


| state | explanation |
|---|---|
| :green_square: | module was successfully built against this kernel
| :orange_square: | module failed to build (but this was expected)
| :red_square: | module failed to build against this kernel
| :grey_heart: | module was not tested against this kernel (e.g. because the kernel lacks v4l2 capabilities)