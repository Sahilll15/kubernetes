# Kubernetes Hands-On

An eight-lab, learn-by-doing Kubernetes course. Every lab is run against a real cluster (minikube locally), with copy-paste commands, expected output, and checkpoints. Theory appears only where it explains what you just ran.

## Live pages

Published via GitHub Pages: open the study home (`index.html`) once Pages is live.

## What's here

| Page | Covers |
|------|--------|
| `index.html` | Study home — the lab track and reference links |
| `architecture-and-tools.html` | The whole machine: tools, cluster architecture, request flow, real-world usage |
| `lab-01-first-cluster.html` | Start a cluster, deploy, scale, self-heal, expose, declarative YAML |
| `lab-02-rolling-updates-config.html` | Rolling updates, rollbacks, ConfigMaps, Secrets |
| `lab-03-networking-exposure.html` | Service types (ClusterIP/NodePort/LoadBalancer), Ingress, CoreDNS |
| `roadmap.html` | Full concept roadmap, block by block |
| `notes/` | Markdown notes (and rendered HTML) |

## The one idea

Kubernetes is declarative: you submit a desired state, and controllers continuously reconcile reality toward it. Every object is a variation on that loop.
