<p align="center">
  <img src="assets/repo-logo.svg" alt="movidius logo" width="100%">
</p>

# movidius
Movidius Neural Compute Stick

An unmodified copy ("`.ori`") of the Movidius Neural Compute Stick SDK
(MvNC SDK 1.07.07: Neural Compute Toolkit 1.07.06 + Neural Compute API
1.07.07), kept for reference and experiments with the Movidius NCS USB stick.

## Directory structure

```
.
└── 1.07.07.ori/
    ├── bin/                    # Neural Compute Toolkit
    │   ├── mvNCCompile.pyc, mvNCProfile.pyc, mvNCCheck.pyc   # compile / profile / check tools
    │   ├── Makefile            #   check, help, example00 ... targets
    │   ├── setup.sh, requirements.txt, requirements_apt.txt, test_install.py
    │   ├── mvnc/, libmvnc.so*, MvNCAPI.mvcmd
    │   ├── Controllers/, Models/, Views/   # toolkit Python modules
    │   ├── data/               #   sample networks (e.g. lenet8.prototxt, googlenet.prototxt)
    │   └── examples/           #   sample data set and scripts (e.g. top5_over_a_dataset.py)
    ├── ncapi/                  # Neural Compute API
    │   ├── setup.sh            #   installs the .deb packages, runs tools/get_models.sh and tools/convert_models.sh
    │   ├── redist/             #   mvnc_1.07_amd64.deb, mvnc-dev_1.07_amd64.deb, python3-mvnc_1.07_all.deb, pi_jessie/
    │   ├── c_examples/         #   ncs-check.c, ncs-threadcheck.c, ncs-fullcheck.c, Makefile
    │   ├── py_examples/        #   classification_example.py, age_gender_example.py, ncs_camera.py, stream_infer/, ...
    │   ├── networks/           #   AlexNet, GoogLeNet, SqueezeNet, Age, Gender
    │   ├── tools/              #   get_models.sh, convert_models.sh, convert_mean.py
    │   └── images/
    └── docs/                   # NCS_Getting_Started, NCS_API, NCS_Toolkit PDFs, release notes, sha512
```

## Requirements

* Movidius Neural Compute Stick (USB)
* Legacy Ubuntu 16.04 x86-64 host (the redistributable packages are `amd64`; a
  Raspberry Pi Jessie set is in `ncapi/redist/pi_jessie/`)
* Python 3 (the toolkit tools are shipped as `.pyc` files and must match the
  Python 3 version they were built for)

## Install

```bash
cd 1.07.07.ori/bin
./setup.sh            # installs third-party software used by the toolkit
make check            # runs test_install.py

cd ../ncapi
./setup.sh            # installs the API .deb packages and prepares the sample networks
```

## Usage

Toolkit examples (from `1.07.07.ori/bin`):

```bash
make help             # list example targets
make example00        # compile lenet8:   python3 ./mvNCCompile.pyc data/lenet8.prototxt -s 12
make example01        # profile GoogLeNet
make example03        # validate lenet8 on a single image
```

C API examples (from `1.07.07.ori/ncapi/c_examples`):

```bash
make                  # builds ncs-check, ncs-threadcheck, ncs-fullcheck (links -lmvnc)
./ncs-check           # prints usage; pass the network directory, not a graph file
```

Python API examples are in `1.07.07.ori/ncapi/py_examples/`
(e.g. `python3 classification_example.py 1` for GoogLeNet, `2` AlexNet,
`3` SqueezeNet; run `ncapi/setup.sh` first so the networks are downloaded
and compiled).

## Tests

The toolkit's `make check` (`test_install.py`) checks the host OS and
Python dependencies; it does not test a connected stick. It uses the legacy
`platform.dist()` API removed in Python 3.8. Actual inference and the C API
examples require the historical SDK installation and the USB device.
No modern Python or hardware compatibility is implied.

## Status

Archived copy of the vendor SDK, kept as originally distributed
(the `.ori` suffix). Several setup scripts download models from external
URLs at install time.

## License

Intel/Movidius "Software Tools License Agreement", see
`1.07.07.ori/bin/LICENSE` and `1.07.07.ori/ncapi/LICENSE`; third-party
licenses for the C examples are in `ncapi/c_examples/LICENSES`.
