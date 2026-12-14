> **Moved to [docker-admission-control](https://github.com/lukas2510/docker-admission-control).** This repository is archived.

# ctrdac-evaluation

Evaluation artifacts for container admission control on Siemens Industrial Edge.
This repository is part of the Bachelor's thesis *"Admission Control for Industrial Edge"* by Lukas Häußler, written at the Chair of Software & Systems Engineering (TUM) in collaboration with Siemens AG and supervised by Prof. Dr. Alexander Pretschner and Dr. Patrick Stöckle.

The companion repository [ctrdac-analysis](https://github.com/lukas2510/ctrdac-analysis) contains the test applications and OPA policies that are exercised in this environment.

## Background

Kubernetes can enforce security policies on workloads before they start through *admission control* (validating webhooks).
Plain Docker / containerd, as used on Industrial Edge devices, has no equivalent mechanism.

[ctrdac](https://github.com/google/ctrdac) (Container Runtime Docker Admission Controller, an open-source tool by Google) closes this gap.
It sits as a proxy between `dockerd` and `containerd`, translates each container specification into a Kubernetes `AdmissionReview`, and forwards it to an admission controller.
Only if the admission controller allows the request does the container start.

This repository provides the artifacts needed to run and inspect that setup: a reference admission webhook, the container configurations under test, and captured example payloads.

## Repository structure

- `ctrdac/` - The ctrdac binary (built from [google/ctrdac](https://github.com/google/ctrdac)).
- `webhook/` - A Python webhook that acts as an admission controller for ctrdac and stores each received payload as JSON.
  See [`webhook/README.md`](webhook/README.md) for the certificate and wiring steps.
- `docker-compose/` - Docker Compose files for the different container configurations under test (for example `secure-compose.yml`, `captest-compose.yml`).
- `images/` - Dockerfiles for building the images used in the tests.
- `manifests/` - Docker image manifests.
- `payloads/` - Payloads that ctrdac sends to the admission controller, grouped by test configuration.
  Each folder captures one test case; the JSON files show the same request in different forms:
  - `nok8s.json` - Payload from ctrdac with the translation mechanism disabled.
  - `k8s.json` - Payload from ctrdac with the translation mechanism enabled (the Kubernetes `AdmissionReview`).
  - `decoded-spec.json` - The Base64-encoded container spec from `nok8s.json`, decoded for inspection.

## How it fits together

```
docker compose up  ->  dockerd  ->  ctrdac  ->  containerd
                                       |
                                       v  (AdmissionReview)
                              admission controller
                              (OPA or webhook/)
                                       |
                                       v  (allow / deny)
```

ctrdac intercepts each container start, translates the spec into an `AdmissionReview`, and forwards it to the admission controller.
The `payloads/` directory contains real examples of these requests, which were used to develop and debug the OPA policies in [ctrdac-analysis](https://github.com/lukas2510/ctrdac-analysis).

## Usage

Set up a host with containerd, Docker, and an admission controller, then place ctrdac between `dockerd` and `containerd`.

- To run the OPA-based policy evaluation, use the setup script and policies in [ctrdac-analysis](https://github.com/lukas2510/ctrdac-analysis) (`setup_ctrdac_opa.sh`).
- To run the Python reference webhook as the admission controller instead of OPA, follow [`webhook/README.md`](webhook/README.md).

The `payloads/` directory can be inspected directly to see what ctrdac sends for each configuration, with and without the Kubernetes translation enabled.

## License and attribution

This repository is published for academic and reference purposes as part of the thesis noted above.
The `ctrdac` binary is Google's open-source tool; see [google/ctrdac](https://github.com/google/ctrdac).
The remaining artifacts (webhook, payloads, compose files, images, manifests) were produced as part of the thesis.
