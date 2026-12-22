# Network engineer to SRE: a Kubernetes, BGP and monitoring lab

This is where I learn the skills for an SRE or DevOps role, building on my network engineering background. I build each piece by hand, break it on purpose, and write down what happened. Everything runs as virtual machines and containers on one laptop, plus a separate AWS account for the cloud side.

Status: Block A (setup) is in progress. The tools are installed and working. The virtual machines, the lab network and the lab AWS account are next. My dated log of what I actually did is in [Lab_notes.md](Lab_notes.md), and the diagrams are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Why

I run a small website on AWS today. I want to understand, and be able to rebuild and repair, the platform underneath this kind of service: the cluster, the routing, the monitoring, and the link to the cloud. My strength is networking, so I put BGP, routing policy and failover at the centre, and add the SRE skills around them that I'm weaker in: monitoring, automation, and handling incidents.

## How I learn

- One topic at a time. A block is finished, and its test passed, before the next one starts.
- Type the commands. No copying whole labs.
- Predict what will happen before changing or breaking something, then compare.
- Fix faults that I did not write. An AI tutor injects them and gives hints in steps, never the finished answer.
- Explain each topic out loud at the end of the session. Whatever I stumble on goes into a review list and comes back later.

## The blocks

| Block | Topic | What I can do at the end |
|---|---|---|
| A | Setup | Laptop, VMs, repo and accounts ready, with nothing private in the repo |
| B | Linux under a container | Explain how a container is a process with namespaces and limits |
| C | Kubernetes core, built with kubeadm | Build a cluster, deploy to it, and expose it |
| D | Kubernetes operations | Back up, upgrade and troubleshoot a cluster |
| E | BGP | Build sessions, apply policy, and explain path selection and failover |
| F | Calico with BGP | Advertise a Kubernetes service to my own router |
| G | Monitoring | Prometheus, Grafana, Zabbix, and my own Python and bash checks and exporter |
| H | AWS, learned by building | IAM, a VPC, Terraform, a VPN with BGP, a load balancer and autoscaling |
| I | Interview practice | Explain the design, troubleshoot out loud, and tell the incident stories |

After these: CI/CD, Ansible and GitOps, then a second site and failover.

## What this lab does and doesn't prove

- BGP here is private, between my own routers and AWS over a VPN. It does not put anything on the public internet.
- Both lab sites are VMs on one laptop. If the laptop is off, everything is off.
- The AWS side lives in a separate lab account and is destroyed after each session. It shows I can build and tear down cloud networking from code, not that I run production there.

## Tools

| For | Tool |
|---|---|
| Virtual machines | VMware Workstation Pro |
| Admin shell | Ubuntu on WSL2, with Git, Ansible, Terraform, kubectl, Python and bash |
| BGP practice | containerlab with FRR |
| Kubernetes | kubeadm, with Calico for networking and BGP |
| Cloud | AWS, built with Terraform |
| Monitoring | Prometheus, Grafana, Alertmanager, Zabbix |
| Code | Python and bash for checks and a BGP exporter, with tests |

I check each tool's current docs before I use it.

## IP and AS plan

| | Site 1 | AWS |
|---|---|---|
| Edge router AS | 65001 | 64512 (Amazon's default) |
| Cluster AS (Calico) | 65011 | n/a |
| Node subnet | 10.1.0.0/24 | 10.3.0.0/16 |
| Pod network | 10.11.0.0/16 | n/a |
| Service network | Set when the cluster is built, outside every range above | n/a |
| Service load balancer prefix | 10.100.0.0/24 | n/a |

Calico defaults to AS 64512, the same as Amazon, so the cluster gets its own number. A second site, with AS 65002, 10.2.0.0/24 and pods 10.12.0.0/16, is planned for later.

## Repo contents

| Path | What it holds |
|---|---|
| [README.md](README.md) | This page |
| [ARCHITECTURE.md](ARCHITECTURE.md) | What I'm building now, and where it is heading |
| [Lab_notes.md](Lab_notes.md) | A dated log of what I did and what happened |

Code, break scripts, Terraform and monitoring files will be added in the blocks that produce them. Secrets, Terraform state, account numbers and my home address are never committed, and every push is scanned first.
