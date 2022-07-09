# Build existing Docker images

Repository contains images for 4 benchmark suites - Renaissance, DaCapo, Scalabench and SPECcpu.
To build these you need benchmarks themselves for Renaissance, DaCapo, and Scalabench JAR files storing the benchmarks are in the git LFS storage ([more info and install instructions](https://git-lfs.github.com/)).
```
git lfs checkout
```

SPECcpu is not publicaly available so you actually need zip archive for it and put it into the `./benchmarks/speccpu` directory.

Then you can build all images using helper script:
```
$ ./build.sh -d <docker|podman>
```

# Create a new benchmark suite image

There are very little dependencies on new benchmark images.
Apart from required software in the list below you need to put in your benchmark suite harness and make sure it can run.
Then just describe how to run it in the duet config and run `duetbench`.

Required software in the image:
* `bash`
* `pgrep`

