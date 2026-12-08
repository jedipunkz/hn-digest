---
source: "https://kubelearn.joesabbagh.com/"
hn_url: "https://news.ycombinator.com/item?id=50804002"
title: "Watch a Kubernetes cluster work, one event at a time"
article_title: "KubeLearn · See how Kubernetes works, packet to Pod"
image: "https://kubelearn.joesabbagh.com/og.png"
author: "milali"
captured_at: "2026-12-08T04:00:25Z"
capture_tool: "hn-digest"
hn_id: 50804002
score: 1
comments: 0
posted_at: "2026-12-08T03:47:44Z"
tags:
  - hacker-news
---

# Watch a Kubernetes cluster work, one event at a time

- HN: [50804002](https://news.ycombinator.com/item?id=50804002)
- Source: [kubelearn.joesabbagh.com](https://kubelearn.joesabbagh.com/)
- Score: 1
- Comments: 0
- Posted: 2026-12-08T03:47:44Z

## Translation

Title: Watch a Kubernetes cluster work, one event at a time
Article title: KubeLearn · See how Kubernetes works, packet to Pod
Description: Watch a Kubernetes cluster work, layer by layer: free interactive lessons that go from the packet on the wire to the Pod running your app.

Article text:
KubeLearn · See how Kubernetes works, packet to Pod
Kube Learn / Lessons Source on GitHub Light mode Every layer, from packet to Pod
Watch a Kubernetes cluster work, one event at a time
Interactive lessons that play out what happens when you run kubectl apply , call a Service or lose a node: API calls, etcd writes, watch events, container runtime calls and real packets, each one decoded field by field. It all runs in your browser, no cluster needed.
Start the first lesson Browse all 50 lessons cluster control plane Controller manager 10.0.0.10:10257 etcd etcd 10.0.0.10:2379 Scheduler 10.0.0.10:10259 API API server 10.0.0.10:6443 node-2 10.0.1.12 >_ kubectl apply -f web.yaml You · kubectl 192.168.1.10 node-1 10.0.1.11 Load balancer 203.0.113.50 shop.example.com Visitor 198.51.100.7 01 / 07 kubectl → API server POST /apis/apps/v1/namespaces/default/deployments How a lesson works
Each event travels between the real parts of a cluster: your laptop, the API server, etcd, a kubelet, a veth pair.
Plain sentences say who acts, what they send and what changes, with the real names and IP addresses.
The decoder lists every field, marks what changed and draws packet headers, down to VXLAN.
What does a packet between two nodes look like?
One ordinary UDP packet. flannel wraps the Pod's own packet in 50 bytes of outer headers.
10.0.1.11:52301 → 10.0.1.12:8472
Where does exit code 137 come from?
Why is my Pod stuck in Pending?
Which Pod does a Service pick?
Why does a Pod that's shutting down still get requests?
How long does Kubernetes wait for a dead node?
Why does my app still see the old config?
What stops a Pod from reading Secrets?
Every lesson runs on the same small demo cluster, so the addresses you learn in one lesson are the ones you see in the next.
Each lesson is a TypeScript file of steps and events. Spotted a wrong field, or want a lesson that isn't here yet? Open an issue or a pull request.

## Original Extract

Watch a Kubernetes cluster work, layer by layer: free interactive lessons that go from the packet on the wire to the Pod running your app.

KubeLearn · See how Kubernetes works, packet to Pod
Kube Learn / Lessons Source on GitHub Light mode Every layer, from packet to Pod
Watch a Kubernetes cluster work, one event at a time
Interactive lessons that play out what happens when you run kubectl apply , call a Service or lose a node: API calls, etcd writes, watch events, container runtime calls and real packets, each one decoded field by field. It all runs in your browser, no cluster needed.
Start the first lesson Browse all 50 lessons cluster control plane Controller manager 10.0.0.10:10257 etcd etcd 10.0.0.10:2379 Scheduler 10.0.0.10:10259 API API server 10.0.0.10:6443 node-2 10.0.1.12 >_ kubectl apply -f web.yaml You · kubectl 192.168.1.10 node-1 10.0.1.11 Load balancer 203.0.113.50 shop.example.com Visitor 198.51.100.7 01 / 07 kubectl → API server POST /apis/apps/v1/namespaces/default/deployments How a lesson works
Each event travels between the real parts of a cluster: your laptop, the API server, etcd, a kubelet, a veth pair.
Plain sentences say who acts, what they send and what changes, with the real names and IP addresses.
The decoder lists every field, marks what changed and draws packet headers, down to VXLAN.
What does a packet between two nodes look like?
One ordinary UDP packet. flannel wraps the Pod's own packet in 50 bytes of outer headers.
10.0.1.11:52301 → 10.0.1.12:8472
Where does exit code 137 come from?
Why is my Pod stuck in Pending?
Which Pod does a Service pick?
Why does a Pod that's shutting down still get requests?
How long does Kubernetes wait for a dead node?
Why does my app still see the old config?
What stops a Pod from reading Secrets?
Every lesson runs on the same small demo cluster, so the addresses you learn in one lesson are the ones you see in the next.
Each lesson is a TypeScript file of steps and events. Spotted a wrong field, or want a lesson that isn't here yet? Open an issue or a pull request.
