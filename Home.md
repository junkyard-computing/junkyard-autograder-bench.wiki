# Wiki

Welcome to the junkyard-autograder-bench wiki!

## Project Abstract

The Junkyard Project aims to repurpose old and unusable smartphones as compute units for distributed computing. One target use case is academic autograding; in the most recent offering of _Intro to Parallel Computing_, 330 students shared just 40 GPU nodes on DSMLP, and demand routinely spiked around deadlines. Student submissions don't need raw GPU power; they need a consistent, available execution environment. Repurposed smartphones fit perfectly: power-efficient, self-contained, standardized, and sourceable at near-zero cost. A dedicated phone cluster eliminates competition for shared HPC resources. This project results in a pipeline that will estimate how many phones are needed to serve a class of $n$ students without meaningful queuing delays.

## Structure of project
```
junkyard-autograder-bench/
├── cluster-bench/                # Scripts and configs for benchmarking the phone cluster
│   ├── opencl/                   # OpenCL workload used in benchmarks
│   ├── qcluster/                 # Qualcomm cluster deployment config
│   └── strawhat/                 # Strawhat cluster deployment, submission scripts, and results
├── opencl-throughput-bench/      # Standalone practical OpenCL throughput benchmark to simulate student runs
|   ├──.devcontainer/             # Configs for containerized OpenCL enviorments on different platforms
│   └── helper_lib/               # Shared OpenCL utility library
├── project-spec/                 # Project specification, LaTeX writeup, and workflow diagrams
├── simulation/                   # Queueing simulator
└── submission-model/             # Pipeline for modeling and generating synthetic submissions
    ├── cse160-data/              # Real CSE 160 data: filtered CSVs, GMM scripts, figures
    ├── id-assigner/              # Rust CLI: assigns anonymized students with mock student IDs
    └── interactive-dev-sessions/ # Rust CLI: infer interactive dev sessions from historic student submissions
```