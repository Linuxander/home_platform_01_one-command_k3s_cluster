# Home Platform 01: One-Command k3s Cluster

## Goal

Build a small Kubernetes (k3s) cluster at home with one command.

Terraform creates the nodes.

Ansible configures them and installs k3s.

## Stack

- Terraform: provisions the nodes (provider: TBD)
- Ansible: OS setup and k3s install
- k3s: lightweight Kubernetes

## Node layout

TBD

## Repo structure

.
├── terraform/      # node provisioning
├── ansible/        # playbooks and inventory
├── scripts/        # the one-command entry point
└── README.md       # this file

## Planned steps

1. Create repo and README outline
2. Choose node layout and Terraform provider
3. Provision nodes with Terraform
4. Configure nodes and install k3s with Ansible
5. Wrap it all in one command
6. Deploy a sample app to prove it works

## Status

Step 1 of 6 in progress.