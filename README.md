# ctrdac-evaluation

This repository contains the code for the Bachelor's thesis *"Admission Control for Industrial Edge"* by Lukas Häußler. The thesis was written at the Chair of Software & Systems Engineering in collaboration with Siemens AG. The thesis was supervised by Prof. Dr. Alexander Pretschner and Dr. Patrick Stöckle.

## Repository Structure

- `cloud-playground/`: Contains Terraform and Ansible configurations to start an EC2 instance on AWS. The instance is set up with all necessary components to test ctrdac. Additionally, the EC2 instance clones the repository `ctrdac-analysis`, which contains the test cases for ctrdac evaluation.
- `ctrdac/`: The executable ctrdac binary.
- `docker-compose/`: Contains Docker Compose files for different configurations.
- `images/`: Includes Dockerfiles for building the necessary images.
- `manifests/`: Contains Docker image manifests.
- `payloads/`: Stores the payloads that ctrdac sends to the admission controller. These are organized into directories based on different Docker Compose configurations.
  - Each folder represents a test case from a specific Docker Compose configuration.
  - Inside each folder, the following JSON files exist:
    - `nok8s.json`: Contains a payload from ctrdac with the translation mechanism disabled.
    - `k8s.json`: Contains a payload from ctrdac with the translation mechanism enabled.
    - `decoded-spec.json`: Stores the decoded Base64-encoded spec from `nok8s.json`.
- `webhook/`: Contains a Python-based webhook that can be used as an admission controller for ctrdac. It stores received payloads as JSON files.
