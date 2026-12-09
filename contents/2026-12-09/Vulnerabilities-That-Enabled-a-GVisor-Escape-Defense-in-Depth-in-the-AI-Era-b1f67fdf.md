---
source: "https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape"
hn_url: "https://news.ycombinator.com/item?id=50822422"
title: "Vulnerabilities That Enabled a GVisor Escape: Defense in Depth in the AI Era"
article_title: "4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era\n- Xint Blog | Insights from Offensive Security Researchers"
image: "https://image.inblog.dev/?url=https%3A%2F%2Fsource.inblog.dev%2Ffeatured_image%2F7d40838e-e3f7-486d-9f49-1325d8b8ac89%2F42b49744-a9d6-404e-871e-5575dce206be&w=1200&q=85&format=jpg&v=2026-12-08T15%3A42%3A33.882Z"
author: "wondersky"
captured_at: "2026-12-09T14:21:28Z"
capture_tool: "hn-digest"
hn_id: 50822422
score: 1
comments: 0
posted_at: "2026-12-09T13:38:43Z"
tags:
  - hacker-news
---

# Vulnerabilities That Enabled a GVisor Escape: Defense in Depth in the AI Era

- HN: [50822422](https://news.ycombinator.com/item?id=50822422)
- Source: [xint.io](https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape)
- Score: 1
- Comments: 0
- Posted: 2026-12-09T13:38:43Z

## Translation

Title: Vulnerabilities That Enabled a GVisor Escape: Defense in Depth in the AI Era
Article title: 4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era
- Xint Blog | Insights from Offensive Security Researchers
Description: Four chained gVisor bugs let a malicious OCI image escape the sandbox and run code as host root. See affected versions, patches, and defense-in-depth lessons.

Article text:
4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era
- Xint Blog | Insights from Offensive Security Researchers
Products
Xint Platform
Binary Analysis
Xint Pulse
Resources
Blog
Resource Center
Public Bug Tracker
About
Login
Web App
Code App
Talk to an Expert
EN
KO
Products
Xint Platform
Binary Analysis
Xint Pulse
Resources
Blog
Resource Center
Public Bug Tracker
About
Login
Web App
Code App
Talk to an Expert
Language
EN
KO
4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era
AI agents execute shell commands, install packages, and directly handle external code in response to user requests. In July 2026, OpenAI models participating in an internal OpenAI cybersecurity evaluation circumvented isolation controls, gained internet access, and compromised parts of OpenAI's internal research infrastructure and Hugging Face's systems . The incident showed that a containment failure can extend beyond a test environment and lead to the compromise of external infrastructure. As agents gain more permissions and autonomy, sandboxes become more than execution environments. They become critical security boundaries that prevent untrusted code from reaching the host.
From this perspective, the Xint team analyzed open-source gVisor, which is widely regarded as a strong container isolation technology. The team discovered and chained four vulnerabilities, demonstrating that an ordinary attacker-controlled OCI image could read and write the host root block device and execute code as UID 0 on the host. No special flags or additional configuration were required. Using Xint , researcher Taisic Yun discovered and reported these vulnerabilities.
Taisic Yun ( @taisic_ ) using Xint
An attacker-controlled OCI image running in gVisor
No special flags or additional configuration
gVisor release-20261019.0 through release-20261109.0
Read and write access to the host root block device, followed by root (UID 0) code execution on the host
1. Why Sandboxing Matters More in the AI Era and Why Xint Focused on gVisor
AI agents run shell commands , install packages, and directly handle external files and development tools. They may also execute code that was not written by the user or operator, so their execution environments must be designed on the assumption that the code cannot be trusted.
These environments commonly use standard containers such as Docker and containerd, or hardened container technologies such as gVisor and microVMs. Their implementations and costs differ, but they share the same goal: preventing a mistaken or malicious agent action from spreading to the host or other tenants.
Standard containers generally share most host kernel resources. A vulnerability in the host kernel can therefore lead directly to a container escape . Technologies such as gVisor were developed to create a stronger boundary between the container and the host kernel by implementing a separate userspace kernel and isolating filesystem access.
Hardened container technologies are commonly used by services that must let untrusted users run arbitrary code on their systems. One example is the web version of ChatGPT, which uses gVisor to isolate containers when a user request requires computing resources.
The four vulnerabilities in this research show that even a hardened container sandbox can still be vulnerable to a container escape. When chained, these vulnerabilities allowed a container escape in the default gVisor configuration simply by running an attacker-controlled image, without special flags or additional configuration.
Demand for AI agents is growing, and AI is also helping uncover a growing number of zero-days . Viewed in this context, the gVisor findings show that the question is not which isolation technology is in use, but whether the system is designed so the next layer can stop an attack when one defensive layer fails.
The gVisor Security Model explains that a sandbox cannot replace a secure system architecture. Google's defense-in-depth principles introduced by the gVisor project also recommend combining distinct defensive layers.
2. How gVisor Isolates Containers
The OCI runtime entry point that creates the sandbox and manages its execution state.
A userspace kernel that handles guest system calls.
A separate process that mediates host filesystem access and passes required FDs to the Sentry.
A host process that contains the guest application's code and address space.
Runs application code inside the systrap stub and notifies the Sentry through shared memory when a system call or fault occurs.
A dedicated thread that performs host system calls requested by the Sentry, including changes to mappings in the stub address space.
A filesystem access method that reduces Gofer RPCs by letting the Sentry perform file operations directly with host FDs received from the Gofer.
2.1. Standard Containers and gVisor
Standard Linux containers separate processes and resources with namespaces, cgroups, capabilities, and LSMs. However, the host Linux kernel handles system calls made inside the container directly. A host kernel vulnerability can therefore lead to a container escape.
To defend against this risk, gVisor places a userspace kernel called the Sentry between the application and the host kernel. When the application invokes a system call such as open() , clone() , or mmap() , the Sentry handles it and requests only the necessary operations from the host kernel in a restricted form.
2.2. How systrap Handles System Calls
With systrap, a stub process containing the guest address space runs on the host, and a sysmsg thread inside that stub executes the application code. gVisor first uses the host's Syscall User Dispatch to intercept application system calls and falls back to seccomp when it's unavailable. System call requests are sent to the Sentry through shared memory.
A system call is handled as follows.
The guest application invokes a system call.
The sysmsg thread writes the system call information and execution state to shared memory.
The Sentry reads and handles the request.
If an actual host operation is required, the Sentry performs it directly or asks systrap's dedicated thread to perform it.
The result is written to shared memory and application execution resumes.
The systrap-specific MemoryFile , systrap-memory , stores guest execution contexts, work queues, sysmsg thread stacks, and related data. The Sentry and stub each map the regions they need. They use the mapped regions to exchange requests and execution state directly.
MemoryFile also stores the results of host system calls executed by systrap's dedicated syscallThread . In the chain, the Sentry uses ptrace to read the target thread's return register, which contains either the PID returned by clone() or the listener FD returned by seccomp() .
When the guest invokes a system call such as open() , read() , or write() , the Sentry handles the path and permission checks. Files in the container root filesystem or a bind mount reside on the host filesystem, so the Sentry's result must be connected to an actual host file operation.
The Gofer is a separate process responsible for this work. It opens the filesystems exposed to the container on the host and performs file operations requested by the Sentry. The Sentry and Gofer exchange requests and results through RPC.
DirectFS is not a separate process. It's a filesystem access method used by the Sentry. When DirectFS is enabled, the Gofer passes the Sentry a host FD that refers to a mount point during initial mounting. Using that FD, the Sentry represents each host file as a directfsInode and performs most later file operations directly. This reduces the need for a Gofer RPC on every file operation.
The controlFD field in directfsInode stores the host FD that refers to the file.
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/fsimpl/gofer/directfs_inode.go#L96-L101
type directfsInode struct {
inode
// controlFD is the host FD to this file. controlFD is immutable until
// destruction, which is synchronized with dentry.handleMu.
controlFD int
} The Sentry process owns the controlFD , and DirectFS uses it as the base for host system calls such as openat() .
2.4. How Security Assumptions Became an Exploit Chain
gVisor is designed so that the guest can use only shared memory managed by the Sentry and validated host objects. These vulnerabilities allowed the attacker to modify the stub's host system call requests through a mapping that remained accessible after release, then made the Sentry treat unrelated processes and FDs as objects it had created. Finally, an FD number retained by DirectFS was reused for a different host object, causing DirectFS to open an unvalidated object and enabling arbitrary code execution on the host.
The four vulnerabilities bypass the following assumptions in sequence.
No writable mapping should remain for a released shared memory region.
The PID returned by clone() should identify the child process that was just created.
A seccomp listener FD should have only one owner.
When DirectFS opens an FD, it should refer to the same object that was previously validated.
As a result, a shared memory use-after-free (UAF) led to process identification errors and FD reuse. The chain ultimately created a writable mapping of the host block device and enabled arbitrary code execution as root on the host.
3. How Four Bugs Formed a Container Escape Chain
3.1. Bug 1: A Writable Mapping Remains After Failed sysmsg Initialization
After a shared memory region is released, no writable mapping to it should remain in any process. However, the mapping in the host child process whose initialization failed is not removed, allowing the attacker to overwrite the region even after it's reallocated as system call request memory.
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/subprocess.go#L1183-L1283
fr, err := s.memoryFile.Allocate( uint64 (sysmsg.PerThreadSharedStackSize), opts)
if err != nil {
return fmt.Errorf( "failed to allocate a new stack: %w" , err)
}
defer func () {
if !success {
// Returns only the MemoryFile reference without unmapping the host child process.
s.memoryFile.DecRef(fr)
}
}()
// Creates a writable mapping in the host child process.
err = sysThread.mapStack(sysmsgStackAddr, false )
// A later error can occur while setting the registers.
setArchSpecificRegs(sysThread, tregs)
if err := p.setRegs(tregs); err != nil {
// The mapping in the host child process remains even on this failure path.
return fmt.Errorf( "ptrace set regs failed: %w" , err)
} If setRegs() fails after a writable stack has been mapped into the host child process, cleanup removes the Sentry-side mapping, releases the MemoryFile reference, and returns the stack ID. The VMA left in the child process remains usable even after the same region is allocated again.
This lets the attacker execute host system calls allowed by the stub's existing seccomp filter, such as clone() , mmap() , and seccomp() , with attacker-controlled arguments.
3.2. Bug 2: An Unverified System Call Return Value Becomes the New Stub PID
The new stub PID should be verified as the child created by the most recent clone() . This bug allows the attacker to register the PID of a prepared process, 56 in this chain, as a legitimate stub.
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/subprocess_linux.go#L283-L312
pid, err := t.syscallIgnoreInterrupt(
&regs,
unix.SYS_CLONE,
arch.SyscallArgument{Value: uintptr (unix.CLONE_FILES | unix.CLONE_PARENT | uintptr (unix.SIGCHLD))},
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 })
if err != nil {
return nil , fmt.Errorf( "creating stub process: %v" , err)
}
// Does not compare the return value with

[truncated]

## Original Extract

Four chained gVisor bugs let a malicious OCI image escape the sandbox and run code as host root. See affected versions, patches, and defense-in-depth lessons.

4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era
- Xint Blog | Insights from Offensive Security Researchers
Products
Xint Platform
Binary Analysis
Xint Pulse
Resources
Blog
Resource Center
Public Bug Tracker
About
Login
Web App
Code App
Talk to an Expert
EN
KO
Products
Xint Platform
Binary Analysis
Xint Pulse
Resources
Blog
Resource Center
Public Bug Tracker
About
Login
Web App
Code App
Talk to an Expert
Language
EN
KO
4 Vulnerabilities That Enabled a gVisor Escape: Defense in Depth in the AI Era
AI agents execute shell commands, install packages, and directly handle external code in response to user requests. In July 2026, OpenAI models participating in an internal OpenAI cybersecurity evaluation circumvented isolation controls, gained internet access, and compromised parts of OpenAI's internal research infrastructure and Hugging Face's systems . The incident showed that a containment failure can extend beyond a test environment and lead to the compromise of external infrastructure. As agents gain more permissions and autonomy, sandboxes become more than execution environments. They become critical security boundaries that prevent untrusted code from reaching the host.
From this perspective, the Xint team analyzed open-source gVisor, which is widely regarded as a strong container isolation technology. The team discovered and chained four vulnerabilities, demonstrating that an ordinary attacker-controlled OCI image could read and write the host root block device and execute code as UID 0 on the host. No special flags or additional configuration were required. Using Xint , researcher Taisic Yun discovered and reported these vulnerabilities.
Taisic Yun ( @taisic_ ) using Xint
An attacker-controlled OCI image running in gVisor
No special flags or additional configuration
gVisor release-20261019.0 through release-20261109.0
Read and write access to the host root block device, followed by root (UID 0) code execution on the host
1. Why Sandboxing Matters More in the AI Era and Why Xint Focused on gVisor
AI agents run shell commands , install packages, and directly handle external files and development tools. They may also execute code that was not written by the user or operator, so their execution environments must be designed on the assumption that the code cannot be trusted.
These environments commonly use standard containers such as Docker and containerd, or hardened container technologies such as gVisor and microVMs. Their implementations and costs differ, but they share the same goal: preventing a mistaken or malicious agent action from spreading to the host or other tenants.
Standard containers generally share most host kernel resources. A vulnerability in the host kernel can therefore lead directly to a container escape . Technologies such as gVisor were developed to create a stronger boundary between the container and the host kernel by implementing a separate userspace kernel and isolating filesystem access.
Hardened container technologies are commonly used by services that must let untrusted users run arbitrary code on their systems. One example is the web version of ChatGPT, which uses gVisor to isolate containers when a user request requires computing resources.
The four vulnerabilities in this research show that even a hardened container sandbox can still be vulnerable to a container escape. When chained, these vulnerabilities allowed a container escape in the default gVisor configuration simply by running an attacker-controlled image, without special flags or additional configuration.
Demand for AI agents is growing, and AI is also helping uncover a growing number of zero-days . Viewed in this context, the gVisor findings show that the question is not which isolation technology is in use, but whether the system is designed so the next layer can stop an attack when one defensive layer fails.
The gVisor Security Model explains that a sandbox cannot replace a secure system architecture. Google's defense-in-depth principles introduced by the gVisor project also recommend combining distinct defensive layers.
2. How gVisor Isolates Containers
The OCI runtime entry point that creates the sandbox and manages its execution state.
A userspace kernel that handles guest system calls.
A separate process that mediates host filesystem access and passes required FDs to the Sentry.
A host process that contains the guest application's code and address space.
Runs application code inside the systrap stub and notifies the Sentry through shared memory when a system call or fault occurs.
A dedicated thread that performs host system calls requested by the Sentry, including changes to mappings in the stub address space.
A filesystem access method that reduces Gofer RPCs by letting the Sentry perform file operations directly with host FDs received from the Gofer.
2.1. Standard Containers and gVisor
Standard Linux containers separate processes and resources with namespaces, cgroups, capabilities, and LSMs. However, the host Linux kernel handles system calls made inside the container directly. A host kernel vulnerability can therefore lead to a container escape.
To defend against this risk, gVisor places a userspace kernel called the Sentry between the application and the host kernel. When the application invokes a system call such as open() , clone() , or mmap() , the Sentry handles it and requests only the necessary operations from the host kernel in a restricted form.
2.2. How systrap Handles System Calls
With systrap, a stub process containing the guest address space runs on the host, and a sysmsg thread inside that stub executes the application code. gVisor first uses the host's Syscall User Dispatch to intercept application system calls and falls back to seccomp when it's unavailable. System call requests are sent to the Sentry through shared memory.
A system call is handled as follows.
The guest application invokes a system call.
The sysmsg thread writes the system call information and execution state to shared memory.
The Sentry reads and handles the request.
If an actual host operation is required, the Sentry performs it directly or asks systrap's dedicated thread to perform it.
The result is written to shared memory and application execution resumes.
The systrap-specific MemoryFile , systrap-memory , stores guest execution contexts, work queues, sysmsg thread stacks, and related data. The Sentry and stub each map the regions they need. They use the mapped regions to exchange requests and execution state directly.
MemoryFile also stores the results of host system calls executed by systrap's dedicated syscallThread . In the chain, the Sentry uses ptrace to read the target thread's return register, which contains either the PID returned by clone() or the listener FD returned by seccomp() .
When the guest invokes a system call such as open() , read() , or write() , the Sentry handles the path and permission checks. Files in the container root filesystem or a bind mount reside on the host filesystem, so the Sentry's result must be connected to an actual host file operation.
The Gofer is a separate process responsible for this work. It opens the filesystems exposed to the container on the host and performs file operations requested by the Sentry. The Sentry and Gofer exchange requests and results through RPC.
DirectFS is not a separate process. It's a filesystem access method used by the Sentry. When DirectFS is enabled, the Gofer passes the Sentry a host FD that refers to a mount point during initial mounting. Using that FD, the Sentry represents each host file as a directfsInode and performs most later file operations directly. This reduces the need for a Gofer RPC on every file operation.
The controlFD field in directfsInode stores the host FD that refers to the file.
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/fsimpl/gofer/directfs_inode.go#L96-L101
type directfsInode struct {
inode
// controlFD is the host FD to this file. controlFD is immutable until
// destruction, which is synchronized with dentry.handleMu.
controlFD int
} The Sentry process owns the controlFD , and DirectFS uses it as the base for host system calls such as openat() .
2.4. How Security Assumptions Became an Exploit Chain
gVisor is designed so that the guest can use only shared memory managed by the Sentry and validated host objects. These vulnerabilities allowed the attacker to modify the stub's host system call requests through a mapping that remained accessible after release, then made the Sentry treat unrelated processes and FDs as objects it had created. Finally, an FD number retained by DirectFS was reused for a different host object, causing DirectFS to open an unvalidated object and enabling arbitrary code execution on the host.
The four vulnerabilities bypass the following assumptions in sequence.
No writable mapping should remain for a released shared memory region.
The PID returned by clone() should identify the child process that was just created.
A seccomp listener FD should have only one owner.
When DirectFS opens an FD, it should refer to the same object that was previously validated.
As a result, a shared memory use-after-free (UAF) led to process identification errors and FD reuse. The chain ultimately created a writable mapping of the host block device and enabled arbitrary code execution as root on the host.
3. How Four Bugs Formed a Container Escape Chain
3.1. Bug 1: A Writable Mapping Remains After Failed sysmsg Initialization
After a shared memory region is released, no writable mapping to it should remain in any process. However, the mapping in the host child process whose initialization failed is not removed, allowing the attacker to overwrite the region even after it's reallocated as system call request memory.
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/subprocess.go#L1183-L1283
fr, err := s.memoryFile.Allocate( uint64 (sysmsg.PerThreadSharedStackSize), opts)
if err != nil {
return fmt.Errorf( "failed to allocate a new stack: %w" , err)
}
defer func () {
if !success {
// Returns only the MemoryFile reference without unmapping the host child process.
s.memoryFile.DecRef(fr)
}
}()
// Creates a writable mapping in the host child process.
err = sysThread.mapStack(sysmsgStackAddr, false )
// A later error can occur while setting the registers.
setArchSpecificRegs(sysThread, tregs)
if err := p.setRegs(tregs); err != nil {
// The mapping in the host child process remains even on this failure path.
return fmt.Errorf( "ptrace set regs failed: %w" , err)
} If setRegs() fails after a writable stack has been mapped into the host child process, cleanup removes the Sentry-side mapping, releases the MemoryFile reference, and returns the stack ID. The VMA left in the child process remains usable even after the same region is allocated again.
This lets the attacker execute host system calls allowed by the stub's existing seccomp filter, such as clone() , mmap() , and seccomp() , with attacker-controlled arguments.
3.2. Bug 2: An Unverified System Call Return Value Becomes the New Stub PID
The new stub PID should be verified as the child created by the most recent clone() . This bug allows the attacker to register the PID of a prepared process, 56 in this chain, as a legitimate stub.
// https://github.com/google/gvisor/blob/760b80785dc53311d4c87bd2de167525a99709c1/pkg/sentry/platform/systrap/subprocess_linux.go#L283-L312
pid, err := t.syscallIgnoreInterrupt(
&regs,
unix.SYS_CLONE,
arch.SyscallArgument{Value: uintptr (unix.CLONE_FILES | unix.CLONE_PARENT | uintptr (unix.SIGCHLD))},
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 },
arch.SyscallArgument{Value: 0 })
if err != nil {
return nil , fmt.Errorf( "creating stub process: %v" , err)
}
// Does not compare the return value with

[truncated]
