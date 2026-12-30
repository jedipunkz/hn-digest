---
source: "https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/"
hn_url: "https://news.ycombinator.com/item?id=51119753"
title: "Kubernetes v1.38: cutting allocations lifts Pod write ceiling 2.7x to 4,800 QPS"
article_title: "Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations | Kubernetes"
image: ""
author: "wondersky"
captured_at: "2026-12-30T15:49:04Z"
capture_tool: "hn-digest"
hn_id: 51119753
score: 3
comments: 0
posted_at: "2026-12-30T15:09:13Z"
tags:
  - hacker-news
---

# Kubernetes v1.38: cutting allocations lifts Pod write ceiling 2.7x to 4,800 QPS

- HN: [51119753](https://news.ycombinator.com/item?id=51119753)
- Source: [kubernetes.io](https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/)
- Score: 3
- Comments: 0
- Posted: 2026-12-30T15:09:13Z

## Translation

Title: Kubernetes v1.38: cutting allocations lifts Pod write ceiling 2.7x to 4,800 QPS
Article title: Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations | Kubernetes
Description: Whenever a large Kubernetes cluster slows down, etcd usually takes the blame. This however has not been the case for many years as Kubernetes stopped requesting multi-gigabyte unpaginated reads from etcd. Closing this gap exposed a very different bottleneck. With enough disk performance headroom, et
[truncated]

Article text:
Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations | Kubernetes
Kubernetes Documentation
2026
Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations
Kubernetes v1.38: Per-Pod PID Limits in Alpha
Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)
Kubernetes v1.38: kubectl user preferences (kuberc) are now stable
Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files
Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta
Kubernetes v1.38: The Lotus of the Heart
Joint Statement on sorona.xyz and Vulnerability Disclosures
Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers
Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention
Scheduling the removal of the kube-proxy IPVS backend
From Working Group to SIG Architecture: spotlight on AI Conformance
Announcing the Workload Conformance Working Group
Why Is My Kubernetes Job Still Pending? Tracing Kueue Admission with Headlamp
The Shift to cgroup v2 in Kubernetes: What You Need to Know
Scaling Kubernetes Workloads with Node Swap
Kubernetes v1.37: Tracking When a PersistentVolumeClaim Was Last Used (Beta)
Kubernetes v1.37: Hardening Container Storage with Bind Mount Options and EmptyDir Permissions
Kubernetes v1.37: Pod-Level Resource Managers graduated to Beta
Kubernetes v1.37: Memory QoS Graduates to Beta
Kubernetes Changed Block Tracking API - Beta Differences
Kubernetes v1.37: Native Histograms Graduates to Beta
Kubernetes v1.37: Scheduler Preemption for In-Place Pod Resize (Alpha)
Kubernetes v1.37: Introducing Node Lifecycle Conditions
Kubernetes v1.37: Advancing Workload-Aware Scheduling
Kubernetes v1.37: KubeletInUserNamespace (aka Rootless mode) Graduates to Beta
Kubernetes v1.37: Scale Workloads to Zero with HorizontalPodAutoscaler
Kubernetes v1.37: etcd RangeStream Cuts Memory Use on Large List Reads
Kubernetes v1.37: Storage Version Migration Enabled by Default
Kubernetes v1.37: Pod Certificates and Cluster Trust Bundles
Kubernetes v1.37: Metrics API graduates to stable
How to Pretty-Print Your Kubernetes YAML as KYAML and Why You'd Want To
Gateway API v1.6: TCPRoute and UDPRoute Graduate to Standard
How the controller-runtime Cache Actually Works, and Why Your Controller Does Not Crash the API Server
Building a Custom Metrics Exporter for Kubernetes
Operating AI/ML Workloads on Kubernetes: A Headlamp Plugin for Kubeflow
Kubernetes Dashboard to Headlamp: A Step-by-Step Guide
Open source maintainership in the age of AI
Introducing the Cluster API plugin for Headlamp
Inspect Volcano workloads faster with Headlamp
See your serverless: introducing the Headlamp plugin for Knative
Spotlight on WG Device Management
From Kubernetes Dashboard to Headlamp: Understanding the Transition
Reconciling the Past: Correcting Records for Unfixed Kubernetes CVEs
Kubernetes v1.36: New Metric for Route Sync in the Cloud Controller Manager
Kubernetes v1.36: Mixed Version Proxy Graduates to Beta
Kubernetes v1.36: Deprecation and removal of Service ExternalIPs
Kubernetes v1.36: Advancing Workload-Aware Scheduling
Kubernetes v1.36: PSI Metrics for Kubernetes Graduates to GA
Kubernetes v1.36: Moving Volume Group Snapshots to GA
Kubernetes v1.36: More Drivers, New Features, and the Next Era of DRA
Kubernetes v1.36: Server-Side Sharded List and Watch
Kubernetes v1.36: Declarative Validation Graduates to GA
Kubernetes v1.36: Admission Policies That Can't Be Deleted
Kubernetes v1.36: Pod-Level Resource Managers (Alpha)
Kubernetes v1.36: In-Place Vertical Scaling for Pod-Level Resources Graduates to Beta
Kubernetes v1.36: Tiered Memory Protection with Memory QoS
Kubernetes v1.36: Staleness Mitigation and Observability for Controllers
Kubernetes v1.36: Mutable Pod Resources for Suspended Jobs (beta)
Kubernetes v1.36: Fine-Grained Kubelet API Authorization Graduates to GA
Kubernetes v1.36: User Namespaces in Kubernetes are finally GA
SELinux Volume Label Changes goes GA (and likely implications in v1.37)
Gateway API v1.5: Moving features to Stable
Announcing Ingress2Gateway 1.0: Your Path to Gateway API
Running Agents on Kubernetes with Agent Sandbox
Securing Production Debugging in Kubernetes
The Invisible Rewrite: Modernizing the Kubernetes Image Promoter
Announcing the AI Gateway Working Group
Before You Migrate: Five Surprising Ingress-NGINX Behaviors You Need to Know
Spotlight on SIG Architecture: API Governance
Introducing Node Readiness Controller
New Conversion from cgroup v1 CPU Shares to v2 CPU Weight
Ingress NGINX: Statement from the Kubernetes Steering and Security Response Committees
Experimenting with Gateway API using kind
Cluster API v1.12: Introducing In-place Updates and Chained Upgrades
Headlamp in 2025: Project Highlights
Announcing the Checkpoint/Restore Working Group
Uniform API server access using clientcmd
Kubernetes v1.35: Restricting executables invoked by kubeconfigs via exec plugin allowList added to kuberc
Kubernetes v1.35: Mutable PersistentVolume Node Affinity (alpha)
Kubernetes v1.35: A Better Way to Pass Service Account Tokens to CSI Drivers
Kubernetes v1.35: Extended Toleration Operators to Support Numeric Comparisons (Alpha)
Kubernetes v1.35: New level of efficiency with in-place Pod restart
2025
Kubernetes 1.35: Enhanced Debugging with Versioned z-pages APIs
Kubernetes v1.35: Watch Based Route Reconciliation in the Cloud Controller Manager
Kubernetes v1.35: Introducing Workload Aware Scheduling
Kubernetes v1.35: Fine-grained Supplemental Groups Control Graduates to GA
Kubernetes v1.35: Kubelet Configuration Drop-in Directory Graduates to GA
Avoiding Zombie Cluster Members When Upgrading to etcd v3.6
Kubernetes 1.35: In-Place Pod Resize Graduates to Stable
Kubernetes v1.35: Job Managed By Goes GA
Kubernetes v1.35: Timbernetes (The World Tree Release)
Kubernetes Configuration Good Practices
Ingress NGINX Retirement: What You Need to Know
Announcing the 2025 Steering Committee Election Results
7 Common Kubernetes Pitfalls (and How I Learned to Avoid Them)
Spotlight on Policy Working Group
Introducing Headlamp Plugin for Karpenter - Scaling and Visibility
Announcing Changed Block Tracking API support (alpha)
Kubernetes v1.34: Pod Level Resources Graduated to Beta
Kubernetes v1.34: Recovery From Volume Expansion Failure (GA)
Kubernetes v1.34: DRA Consumable Capacity
Kubernetes v1.34: Pods Report DRA Resource Health
Kubernetes v1.34: Moving Volume Group Snapshots to v1beta2
Kubernetes v1.34: Decoupled Taint Manager Is Now Stable
Kubernetes v1.34: Autoconfiguration for Node Cgroup Driver Goes GA
Kubernetes v1.34: Mutable CSI Node Allocatable Graduates to Beta
Kubernetes v1.34: Use An Init Container To Define App Environment Variables
Kubernetes v1.34: Snapshottable API server cache
Kubernetes v1.34: VolumeAttributesClass for Volume Modification GA
Kubernetes v1.34: Pod Replacement Policy for Jobs Goes GA
Kubernetes v1.34: PSI Metrics for Kubernetes Graduates to Beta
Kubernetes v1.34: Service Account Token Integration for Image Pulls Graduates to Beta
Kubernetes v1.34: Introducing CPU Manager Static Policy Option for Uncore Cache Alignment
Kubernetes v1.34: DRA has graduated to GA
Kubernetes v1.34: Finer-Grained Control Over Container Restarts
Kubernetes v1.34: User preferences (kuberc) are available for testing in kubectl 1.34
Kubernetes v1.34: Of Wind & Will (O' WaW)
Tuning Linux Swap for Kubernetes: A Deep Dive
Introducing Headlamp AI Assistant
Post-Quantum Cryptography in Kubernetes
Navigating Failures in Pods With Devices
Image Compatibility In Cloud Native Environments
Enhancing Kubernetes Event Management with Custom Aggregation
Introducing Gateway API Inference Extension
Start Sidecar First: How To Avoid Snags
Gateway API v1.3.0: Advancements in Request Mirroring, CORS, Gateway Merging, and Retry Budgets
Kubernetes v1.33: In-Place Pod Resize Graduated to Beta
Kubernetes 1.33: Job's SuccessPolicy Goes GA
Kubernetes v1.33: Updates to Container Lifecycle
Kubernetes v1.33: Job's Backoff Limit Per Index Goes GA
Kubernetes v1.33: Image Pull Policy the way you always thought it worked!
Kubernetes v1.33: Streaming List responses
Kubernetes 1.33: Volume Populators Graduate to GA
Kubernetes v1.33: From Secrets to Service Accounts: Kubernetes Image Pulls Evolved
Kubernetes v1.33: Fine-grained SupplementalGroups Control Graduates to Beta
Kubernetes v1.33: Prevent PersistentVolume Leaks When Deleting out of Order graduates to GA
Kubernetes v1.33: Mutable CSI Node Allocatable Count
Kubernetes v1.33: New features in DRA
Kubernetes v1.33: Storage Capacity Scoring of Nodes for Dynamic Provisioning (alpha)
Kubernetes v1.33: Image Volumes graduate to beta!
Kubernetes v1.33: HorizontalPodAutoscaler Configurable Tolerance
Kubernetes v1.33: User Namespaces enabled by default!
Kubernetes v1.33: Continuing the transition from Endpoints to EndpointSlices
Kubernetes Multicontainer Pods: An Overview
Introducing kube-scheduler-simulator
Fresh Swap Features for Linux Users in Kubernetes 1.32
Ingress-nginx CVE-2025-1974: What You Need to Know
The Cloud Controller Manager Chicken and Egg Problem
Spotlight on SIG Architecture: Enhancements
2024
Kubernetes 1.32: Moving Volume Group Snapshots to Beta
Enhancing Kubernetes API Server Efficiency with API Streaming
Kubernetes v1.32 Adds A New CPU Manager Static Policy Option For Strict CPU Reservation
Kubernetes v1.32: Memory Manager Goes GA
Kubernetes v1.32: QueueingHint Brings a New Possibility to Optimize Pod Scheduling
Gateway API v1.2: WebSockets, Timeouts, Retries, and More
How we built a dynamic Kubernetes API Server for the API Aggregation Layer in Cozystack
Spotlight on Kubernetes Upstream Training in Japan
Announcing the 2024 Steering Committee Election Results
Spotlight on CNCF Deaf and Hard-of-hearing Working Group (DHHWG)
Kubernetes v1.31: kubeadm v1beta4
Kubernetes v1.31: New Kubernetes CPUManager Static Policy: Distribute CPUs Across Cores
Kubernetes 1.31: Fine-grained SupplementalGroups control
Kubernetes 1.31: Custom Profiling in Kubectl Debug Graduates to Beta
Kubernetes 1.31: Autoconfiguration For Node Cgroup Driver (beta)
Kubernetes 1.31: Streaming Transitions from SPDY to WebSockets
Kubernetes 1.31: Pod Failure Policy for Jobs Goes GA
Kubernetes 1.31: Read Only Volumes Based On OCI Artifacts (alpha)
Kubernetes 1.31: Prevent PersistentVolume Leaks When Deleting out of Order
Kubernetes 1.31: MatchLabelKeys in PodAffinity graduates to beta
Kubernetes v1.31: Accelerating Cluster Performance with Consistent Reads from Cache
Kubernetes 1.31: VolumeAttributesClass for Volume Modification Beta
Kubernetes v1.31: PersistentVolume Last Phase Transition Time Moves to GA
Kubernetes 1.31: Moving cgroup v1 Support into Maintenance Mode
Introducing Feature Gates to Client-Go: Enhancing Flexibility and Control
Spotlight on SIG API Machinery
Kubernetes Removals and Major Changes In v1.31
Completing the largest migration in Kubernetes history
Gateway API v1.1: Service mesh, GRPCRoute, and a whole lot more
Container Runtime Interface streaming explained
Kubernetes 1.30: Preventing unauthorized volume mode conversion moves to GA
Kubernetes 1.30: Multi-Webhook and Modular Authorization Made Much Easier
Kubernetes 1.30: Structured Authentication Configuration Moves to Beta
Kubernetes 1.30: Validating Admission Policy Is Generally Available
Kubernetes 1.30: Read-only volume mounts can be finally literally read-only
Kubernetes 1.30: Beta Support For Pods With User Namespaces
Spotlight on SIG Architecture: Code Organization
DIY: Create Your Own Cloud with Kubernetes (Part 3)
DIY: Create Your Own Cloud with Kubernetes (Part 2)
DIY: Create Your Own Cloud with Kubernetes (Part 1)
Introducing the Windows Operational Readiness Specification
CRI-O: Applying seccomp profiles from OCI registries
Spotlight on SIG Cloud Provider
A look into the Kubernetes Book Club
Image Filesystem: Configuring Kubernetes to store containers on a separate filesystem
Spotlight on SIG Release (Release Team Sub

[truncated]

## Original Extract

Whenever a large Kubernetes cluster slows down, etcd usually takes the blame. This however has not been the case for many years as Kubernetes stopped requesting multi-gigabyte unpaginated reads from etcd. Closing this gap exposed a very different bottleneck. With enough disk performance headroom, et
[truncated]

Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations | Kubernetes
Kubernetes Documentation
2026
Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations
Kubernetes v1.38: Per-Pod PID Limits in Alpha
Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)
Kubernetes v1.38: kubectl user preferences (kuberc) are now stable
Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files
Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta
Kubernetes v1.38: The Lotus of the Heart
Joint Statement on sorona.xyz and Vulnerability Disclosures
Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers
Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention
Scheduling the removal of the kube-proxy IPVS backend
From Working Group to SIG Architecture: spotlight on AI Conformance
Announcing the Workload Conformance Working Group
Why Is My Kubernetes Job Still Pending? Tracing Kueue Admission with Headlamp
The Shift to cgroup v2 in Kubernetes: What You Need to Know
Scaling Kubernetes Workloads with Node Swap
Kubernetes v1.37: Tracking When a PersistentVolumeClaim Was Last Used (Beta)
Kubernetes v1.37: Hardening Container Storage with Bind Mount Options and EmptyDir Permissions
Kubernetes v1.37: Pod-Level Resource Managers graduated to Beta
Kubernetes v1.37: Memory QoS Graduates to Beta
Kubernetes Changed Block Tracking API - Beta Differences
Kubernetes v1.37: Native Histograms Graduates to Beta
Kubernetes v1.37: Scheduler Preemption for In-Place Pod Resize (Alpha)
Kubernetes v1.37: Introducing Node Lifecycle Conditions
Kubernetes v1.37: Advancing Workload-Aware Scheduling
Kubernetes v1.37: KubeletInUserNamespace (aka Rootless mode) Graduates to Beta
Kubernetes v1.37: Scale Workloads to Zero with HorizontalPodAutoscaler
Kubernetes v1.37: etcd RangeStream Cuts Memory Use on Large List Reads
Kubernetes v1.37: Storage Version Migration Enabled by Default
Kubernetes v1.37: Pod Certificates and Cluster Trust Bundles
Kubernetes v1.37: Metrics API graduates to stable
How to Pretty-Print Your Kubernetes YAML as KYAML and Why You'd Want To
Gateway API v1.6: TCPRoute and UDPRoute Graduate to Standard
How the controller-runtime Cache Actually Works, and Why Your Controller Does Not Crash the API Server
Building a Custom Metrics Exporter for Kubernetes
Operating AI/ML Workloads on Kubernetes: A Headlamp Plugin for Kubeflow
Kubernetes Dashboard to Headlamp: A Step-by-Step Guide
Open source maintainership in the age of AI
Introducing the Cluster API plugin for Headlamp
Inspect Volcano workloads faster with Headlamp
See your serverless: introducing the Headlamp plugin for Knative
Spotlight on WG Device Management
From Kubernetes Dashboard to Headlamp: Understanding the Transition
Reconciling the Past: Correcting Records for Unfixed Kubernetes CVEs
Kubernetes v1.36: New Metric for Route Sync in the Cloud Controller Manager
Kubernetes v1.36: Mixed Version Proxy Graduates to Beta
Kubernetes v1.36: Deprecation and removal of Service ExternalIPs
Kubernetes v1.36: Advancing Workload-Aware Scheduling
Kubernetes v1.36: PSI Metrics for Kubernetes Graduates to GA
Kubernetes v1.36: Moving Volume Group Snapshots to GA
Kubernetes v1.36: More Drivers, New Features, and the Next Era of DRA
Kubernetes v1.36: Server-Side Sharded List and Watch
Kubernetes v1.36: Declarative Validation Graduates to GA
Kubernetes v1.36: Admission Policies That Can't Be Deleted
Kubernetes v1.36: Pod-Level Resource Managers (Alpha)
Kubernetes v1.36: In-Place Vertical Scaling for Pod-Level Resources Graduates to Beta
Kubernetes v1.36: Tiered Memory Protection with Memory QoS
Kubernetes v1.36: Staleness Mitigation and Observability for Controllers
Kubernetes v1.36: Mutable Pod Resources for Suspended Jobs (beta)
Kubernetes v1.36: Fine-Grained Kubelet API Authorization Graduates to GA
Kubernetes v1.36: User Namespaces in Kubernetes are finally GA
SELinux Volume Label Changes goes GA (and likely implications in v1.37)
Gateway API v1.5: Moving features to Stable
Announcing Ingress2Gateway 1.0: Your Path to Gateway API
Running Agents on Kubernetes with Agent Sandbox
Securing Production Debugging in Kubernetes
The Invisible Rewrite: Modernizing the Kubernetes Image Promoter
Announcing the AI Gateway Working Group
Before You Migrate: Five Surprising Ingress-NGINX Behaviors You Need to Know
Spotlight on SIG Architecture: API Governance
Introducing Node Readiness Controller
New Conversion from cgroup v1 CPU Shares to v2 CPU Weight
Ingress NGINX: Statement from the Kubernetes Steering and Security Response Committees
Experimenting with Gateway API using kind
Cluster API v1.12: Introducing In-place Updates and Chained Upgrades
Headlamp in 2025: Project Highlights
Announcing the Checkpoint/Restore Working Group
Uniform API server access using clientcmd
Kubernetes v1.35: Restricting executables invoked by kubeconfigs via exec plugin allowList added to kuberc
Kubernetes v1.35: Mutable PersistentVolume Node Affinity (alpha)
Kubernetes v1.35: A Better Way to Pass Service Account Tokens to CSI Drivers
Kubernetes v1.35: Extended Toleration Operators to Support Numeric Comparisons (Alpha)
Kubernetes v1.35: New level of efficiency with in-place Pod restart
2025
Kubernetes 1.35: Enhanced Debugging with Versioned z-pages APIs
Kubernetes v1.35: Watch Based Route Reconciliation in the Cloud Controller Manager
Kubernetes v1.35: Introducing Workload Aware Scheduling
Kubernetes v1.35: Fine-grained Supplemental Groups Control Graduates to GA
Kubernetes v1.35: Kubelet Configuration Drop-in Directory Graduates to GA
Avoiding Zombie Cluster Members When Upgrading to etcd v3.6
Kubernetes 1.35: In-Place Pod Resize Graduates to Stable
Kubernetes v1.35: Job Managed By Goes GA
Kubernetes v1.35: Timbernetes (The World Tree Release)
Kubernetes Configuration Good Practices
Ingress NGINX Retirement: What You Need to Know
Announcing the 2025 Steering Committee Election Results
7 Common Kubernetes Pitfalls (and How I Learned to Avoid Them)
Spotlight on Policy Working Group
Introducing Headlamp Plugin for Karpenter - Scaling and Visibility
Announcing Changed Block Tracking API support (alpha)
Kubernetes v1.34: Pod Level Resources Graduated to Beta
Kubernetes v1.34: Recovery From Volume Expansion Failure (GA)
Kubernetes v1.34: DRA Consumable Capacity
Kubernetes v1.34: Pods Report DRA Resource Health
Kubernetes v1.34: Moving Volume Group Snapshots to v1beta2
Kubernetes v1.34: Decoupled Taint Manager Is Now Stable
Kubernetes v1.34: Autoconfiguration for Node Cgroup Driver Goes GA
Kubernetes v1.34: Mutable CSI Node Allocatable Graduates to Beta
Kubernetes v1.34: Use An Init Container To Define App Environment Variables
Kubernetes v1.34: Snapshottable API server cache
Kubernetes v1.34: VolumeAttributesClass for Volume Modification GA
Kubernetes v1.34: Pod Replacement Policy for Jobs Goes GA
Kubernetes v1.34: PSI Metrics for Kubernetes Graduates to Beta
Kubernetes v1.34: Service Account Token Integration for Image Pulls Graduates to Beta
Kubernetes v1.34: Introducing CPU Manager Static Policy Option for Uncore Cache Alignment
Kubernetes v1.34: DRA has graduated to GA
Kubernetes v1.34: Finer-Grained Control Over Container Restarts
Kubernetes v1.34: User preferences (kuberc) are available for testing in kubectl 1.34
Kubernetes v1.34: Of Wind & Will (O' WaW)
Tuning Linux Swap for Kubernetes: A Deep Dive
Introducing Headlamp AI Assistant
Post-Quantum Cryptography in Kubernetes
Navigating Failures in Pods With Devices
Image Compatibility In Cloud Native Environments
Enhancing Kubernetes Event Management with Custom Aggregation
Introducing Gateway API Inference Extension
Start Sidecar First: How To Avoid Snags
Gateway API v1.3.0: Advancements in Request Mirroring, CORS, Gateway Merging, and Retry Budgets
Kubernetes v1.33: In-Place Pod Resize Graduated to Beta
Kubernetes 1.33: Job's SuccessPolicy Goes GA
Kubernetes v1.33: Updates to Container Lifecycle
Kubernetes v1.33: Job's Backoff Limit Per Index Goes GA
Kubernetes v1.33: Image Pull Policy the way you always thought it worked!
Kubernetes v1.33: Streaming List responses
Kubernetes 1.33: Volume Populators Graduate to GA
Kubernetes v1.33: From Secrets to Service Accounts: Kubernetes Image Pulls Evolved
Kubernetes v1.33: Fine-grained SupplementalGroups Control Graduates to Beta
Kubernetes v1.33: Prevent PersistentVolume Leaks When Deleting out of Order graduates to GA
Kubernetes v1.33: Mutable CSI Node Allocatable Count
Kubernetes v1.33: New features in DRA
Kubernetes v1.33: Storage Capacity Scoring of Nodes for Dynamic Provisioning (alpha)
Kubernetes v1.33: Image Volumes graduate to beta!
Kubernetes v1.33: HorizontalPodAutoscaler Configurable Tolerance
Kubernetes v1.33: User Namespaces enabled by default!
Kubernetes v1.33: Continuing the transition from Endpoints to EndpointSlices
Kubernetes Multicontainer Pods: An Overview
Introducing kube-scheduler-simulator
Fresh Swap Features for Linux Users in Kubernetes 1.32
Ingress-nginx CVE-2025-1974: What You Need to Know
The Cloud Controller Manager Chicken and Egg Problem
Spotlight on SIG Architecture: Enhancements
2024
Kubernetes 1.32: Moving Volume Group Snapshots to Beta
Enhancing Kubernetes API Server Efficiency with API Streaming
Kubernetes v1.32 Adds A New CPU Manager Static Policy Option For Strict CPU Reservation
Kubernetes v1.32: Memory Manager Goes GA
Kubernetes v1.32: QueueingHint Brings a New Possibility to Optimize Pod Scheduling
Gateway API v1.2: WebSockets, Timeouts, Retries, and More
How we built a dynamic Kubernetes API Server for the API Aggregation Layer in Cozystack
Spotlight on Kubernetes Upstream Training in Japan
Announcing the 2024 Steering Committee Election Results
Spotlight on CNCF Deaf and Hard-of-hearing Working Group (DHHWG)
Kubernetes v1.31: kubeadm v1beta4
Kubernetes v1.31: New Kubernetes CPUManager Static Policy: Distribute CPUs Across Cores
Kubernetes 1.31: Fine-grained SupplementalGroups control
Kubernetes 1.31: Custom Profiling in Kubectl Debug Graduates to Beta
Kubernetes 1.31: Autoconfiguration For Node Cgroup Driver (beta)
Kubernetes 1.31: Streaming Transitions from SPDY to WebSockets
Kubernetes 1.31: Pod Failure Policy for Jobs Goes GA
Kubernetes 1.31: Read Only Volumes Based On OCI Artifacts (alpha)
Kubernetes 1.31: Prevent PersistentVolume Leaks When Deleting out of Order
Kubernetes 1.31: MatchLabelKeys in PodAffinity graduates to beta
Kubernetes v1.31: Accelerating Cluster Performance with Consistent Reads from Cache
Kubernetes 1.31: VolumeAttributesClass for Volume Modification Beta
Kubernetes v1.31: PersistentVolume Last Phase Transition Time Moves to GA
Kubernetes 1.31: Moving cgroup v1 Support into Maintenance Mode
Introducing Feature Gates to Client-Go: Enhancing Flexibility and Control
Spotlight on SIG API Machinery
Kubernetes Removals and Major Changes In v1.31
Completing the largest migration in Kubernetes history
Gateway API v1.1: Service mesh, GRPCRoute, and a whole lot more
Container Runtime Interface streaming explained
Kubernetes 1.30: Preventing unauthorized volume mode conversion moves to GA
Kubernetes 1.30: Multi-Webhook and Modular Authorization Made Much Easier
Kubernetes 1.30: Structured Authentication Configuration Moves to Beta
Kubernetes 1.30: Validating Admission Policy Is Generally Available
Kubernetes 1.30: Read-only volume mounts can be finally literally read-only
Kubernetes 1.30: Beta Support For Pods With User Namespaces
Spotlight on SIG Architecture: Code Organization
DIY: Create Your Own Cloud with Kubernetes (Part 3)
DIY: Create Your Own Cloud with Kubernetes (Part 2)
DIY: Create Your Own Cloud with Kubernetes (Part 1)
Introducing the Windows Operational Readiness Specification
CRI-O: Applying seccomp profiles from OCI registries
Spotlight on SIG Cloud Provider
A look into the Kubernetes Book Club
Image Filesystem: Configuring Kubernetes to store containers on a separate filesystem
Spotlight on SIG Release (Release Team Sub

[truncated]
