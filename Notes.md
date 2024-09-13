Welcome to the IS373 wiki!


**branches:**
- main,
- develop,
- QA

**Topics to cover:**
- containerization,
- Ubuntu for Mac,
- Docker vs Kubernetes


# Beginner Docker Guide

## 1. Virtualization

**Virtualization** allows multiple virtual machines (VMs) to run on a single physical machine, managed by a hypervisor.

- **Type 1 Hypervisor**: Runs on hardware (e.g., VMware ESXi).
- **Type 2 Hypervisor**: Runs on OS (e.g., VirtualBox).

### Benefits:
- **Efficiency**: Multiple VMs share resources.
- **Isolation**: Problems in one VM don’t affect others.
- **Flexibility**: Easy to create, modify, or delete VMs.

### History of Virtualization

Virtualization has evolved significantly since its inception:

- **1960s**: IBM developed virtualization for mainframe computers to run multiple operating systems, maximizing hardware utilization.
- **1990s**: Virtualization gained traction with the rise of x86 architecture. VMware was a pioneer, introducing software-based virtualization for servers and desktops.
- **2000s**: Cloud computing growth led to widespread adoption of virtualization for cost-effective resource management and scalability.
- **Present**: Virtualization is now foundational for cloud services, containerization (e.g., Docker), and orchestration platforms (e.g., Kubernetes).

## 2. Containerization

**Containerization** is a lightweight alternative to virtualization that allows applications to run in isolated environments called containers. Unlike virtual machines, containers share the host operating system's kernel but have their own file system, network, and process space.

### Key Concepts:

- **Docker**: A popular containerization platform that enables developers to package applications with all dependencies into a container, ensuring consistency across environments.
- **Images**: Immutable snapshots that define the contents and configuration of a container.
- **Containers**: Instances of Docker images that run applications in isolated environments.
- **Registry**: A repository where Docker images are stored (e.g., Docker Hub).

### Benefits:

- **Lightweight**: Containers are smaller and faster to start than virtual machines because they share the host OS kernel.
- **Consistency**: "Works on my machine" problems are minimized since containers ensure the application runs the same way in development, testing, and production environments.
- **Efficiency**: Containers use fewer resources as they do not require a full operating system for each instance.
- **Scalability**: Easily scale applications horizontally by spinning up more container instances.

### History of Containerization

Containerization evolved as an alternative to traditional virtualization:

- **1979**: The concept began with Unix chroot, isolating file systems.
- **2000s**: Linux introduced containers with technologies like cgroups and namespaces.
- **2013**: Docker revolutionized containerization by providing a simple platform and tooling, making it accessible to developers and operations teams.
- **Present**: Containerization is a core technology for microservices, DevOps, and cloud-native development, often managed with orchestration tools like Kubernetes.

## 3. Virtualization vs. Containerization

Both virtualization and containerization are technologies that allow you to run multiple environments on a single physical machine, but they achieve this in different ways and have unique advantages.

### Comparison Table

| Feature                   | **Virtualization**                               | **Containerization**                              |
|---------------------------|--------------------------------------------------|---------------------------------------------------|
| **Definition**            | Running multiple virtual machines (VMs) on a single physical host. | Running multiple containers sharing the host OS kernel. |
| **Isolation Level**       | Strong isolation with separate OS for each VM.   | Lightweight isolation with shared OS kernel.      |
| **Resource Usage**        | High, as each VM runs a full OS instance.        | Low, since containers share the host OS.          |
| **Performance**           | Slight overhead due to the full OS for each VM.  | Near-native performance due to lightweight nature.|
| **Startup Time**          | Slow, takes minutes to boot a full OS.           | Fast, takes seconds to start a container.         |
| **Flexibility**           | Supports different operating systems and versions on the same hardware. | Limited to the host OS type (e.g., all Linux-based). |
| **Size**                  | Large, typically gigabytes due to full OS images. | Small, typically megabytes due to shared OS layers.|
| **Use Cases**             | Running legacy applications, different OS environments, complex applications requiring full OS capabilities. | Microservices, DevOps, continuous integration/continuous deployment (CI/CD) pipelines, cloud-native applications. |
| **Management**            | Managed by hypervisors like VMware, VirtualBox.  | Managed by container engines like Docker and orchestration tools like Kubernetes. |
| **Security**              | VMs provide strong isolation with separate kernels. | Containers have a shared kernel, so they need robust security practices to avoid vulnerabilities. |

### Key Differences:

1. **Isolation**: Virtualization provides stronger isolation since each VM runs its own OS, whereas containers share the host OS kernel, making them lighter but less isolated.

2. **Resource Consumption**: Virtual machines are heavier as they require more memory and storage due to the complete OS for each VM. Containers, being lightweight, consume fewer resources because they share the OS kernel and only include the necessary dependencies.

3. **Performance**: Containers generally offer better performance due to their lightweight nature and faster startup times. Virtual machines may have overhead due to the need to virtualize the entire OS stack.

4. **Portability**: Both technologies offer portability, but containers provide more flexibility for developers to move applications across different environments without worrying about OS dependencies.

5. **Security**: Virtual machines are more secure as they provide complete isolation between the guest operating systems. Containers share the same OS kernel, making them more vulnerable if a container is compromised.

### Conclusion

Both virtualization and containerization have their place in modern IT infrastructure:

- **Virtualization** is best suited for applications requiring complete OS environments, legacy systems, or different OS types on the same hardware.
- **Containerization** is ideal for microservices, cloud-native applications, and environments where speed, resource efficiency, and scalability are essential.

By understanding the differences, you can choose the right technology based on your application's needs, infrastructure, and scalability requirements.

## 4. Scaling: Horizontal vs. Vertical

- **Vertical Scaling**: Adding more power (CPU/RAM) to a machine.
  - **Pros**: Simple, no app changes.
  - **Cons**: Limited by machine capacity, costly.
  
- **Horizontal Scaling**: Adding more machines.
  - **Pros**: Better fault tolerance, handles more traffic.
  - **Cons**: More complex, needs distributed app design.

## 5. Threading

**Threading** allows a single process to perform multiple tasks simultaneously using separate threads.

- **Benefits**: Improved performance, responsiveness.
- **How It Works**: Threads share memory; need management to avoid conflicts.

## 6. Kubernetes and Docker

- **Docker**: Packages apps into containers for portability.
- **Kubernetes**: Orchestrates container management (deploy, scale, operate).

**Combined Benefits**:
- **Scalability**: Kubernetes scales containers based on demand.
- **Portability**: Docker containers run anywhere.

## 7. Kernel Operating Systems

- **Kernel Layer**: Core OS layer managing hardware resources.
- **Application Layer**: User-facing applications interacting with the kernel.

### Diagram:

![Kernel OS Diagram](/images/Kernel_Layout.svg.png)

## 8. The Twelve Factors

The Twelve-Factor App methodology defines best practices for building scalable and maintainable software-as-a-service (SaaS) applications:

I. **Codebase**: One codebase tracked in revision control, many deploys  
II. **Dependencies**: Explicitly declare and isolate dependencies  
III. **Config**: Store config in the environment  
IV. **Backing services**: Treat backing services as attached resources  
V. **Build, release, run**: Strictly separate build and run stages  
VI. **Processes**: Execute the app as one or more stateless processes  
VII. **Port binding**: Export services via port binding  
VIII. **Concurrency**: Scale out via the process model  
IX. **Disposability**: Maximize robustness with fast startup and graceful shutdown  
X. **Dev/prod parity**: Keep development, staging, and production as similar as possible  
XI. **Logs**: Treat logs as event streams  
XII. **Admin processes**: Run admin/management tasks as one-off processes
