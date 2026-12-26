<a href="https://nathanganderson.com/"><picture><source media="(max-width: 600px)" srcset="assets/banner-mobile.svg"><img src="assets/banner.svg" width="100%" alt="Nathan Anderson, Senior DevOps Engineer. Reliable by design. Boring on purpose."></picture></a>

I set the platform, pipeline and monitoring standards that other engineering teams build on, and I stay hands-on with the Kubernetes and AWS underneath them.

**[Portfolio](https://nathanganderson.com/)** · **[LinkedIn](https://www.linkedin.com/in/nathanganderson/)** · **[Arcade](https://nathanganderson.com/arcade/)** (three browser games I wrote from scratch)

### What I do at work

- **Platform:** made containers the default way to ship, and tune the shared Kubernetes platform
- **Delivery:** designed the reusable pipeline standard, with compliance scanning built in, and five teams have come to me for help with theirs
- **Cloud:** led the evaluation behind a major on-prem-to-cloud migration
- **Reliability:** wrote the monitoring and alerting standards, and built the Grafana pack every new Kubernetes service gets by default
- **Direction:** run the DevOps backlog and set technical direction across projects
- **Mentoring:** a constant part of how I work, through pairing, training and mock interviews

### Design decisions I can show you

Work systems stay private, so these cover the platform I designed and run at home: a k3s cluster on four Proxmox mini PCs and one bare-metal server, with 15+ apps, including a class-booking app for gym members.

| Write-up | The decision |
| --- | --- |
| [Kubernetes platform](https://nathanganderson.com/work/kubernetes-platform/) | What to make redundant, and which single point of failure to accept |
| [Fleet automation](https://nathanganderson.com/work/fleet-automation/) | Staged kernel rollouts, tested over 63,000 simulated restarts |
| [Registry and CI](https://nathanganderson.com/work/registry-cicd/) | Owning the image supply chain, and the failures that come with it |
| [AI gateway](https://nathanganderson.com/work/ai-gateway/) | One shared service in place of a dozen integrations |
| [Public services](https://nathanganderson.com/work/public-services/) | Running a public app without opening a port for it |

### What I work with

- **Platform:** Kubernetes (CKA), Docker, Helm, Argo CD, Linux
- **Infrastructure and delivery:** Terraform, Ansible, Jenkins, GitHub Actions, Azure DevOps
- **Cloud and monitoring:** AWS, Azure, Prometheus, Grafana, Dynatrace
- **Code and data:** Python, Bash, JavaScript, PostgreSQL, MySQL, MongoDB

### About the repos here

Most of my code is private because it runs my house. [arcade](https://github.com/PhantomQuad/arcade) is public: three browser games with no engine and no libraries. For the infrastructure work, start with the write-ups above.
