    <div align="center">

    <a href="https://linkedin.com/in/3bdo7amouda"><img src="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/main/assets/header.svg" width="100%" alt="Abdelrahman Hamouda — DevOps Engineer"/></a>

    <br/>

    <a href="https://linkedin.com/in/3bdo7amouda"><img src="https://img.shields.io/badge/linkedin-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn"/></a>
    <a href="mailto:abdelrahman.hamouda29@gmail.com"><img src="https://img.shields.io/badge/email-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email"/></a>
    <a href="https://credly.com/users/3bdo7amouda"><img src="https://img.shields.io/badge/credly-0d1117?style=for-the-badge&logo=credly&logoColor=FF6B00" alt="Credly"/></a>
    <a href="https://3bdo7amouda.github.io/Landing-Page/"><img src="https://img.shields.io/badge/portfolio-0d1117?style=for-the-badge&logo=googlechrome&logoColor=22D3EE" alt="Portfolio"/></a>

    </div>

    <img src="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/main/assets/divider.svg" width="100%" alt=""/>

    ### `00` &nbsp;about

    I'm a DevOps engineer who turns release day into a non-event. I build the pipelines, platforms and guardrails that let teams ship to production often and safely: **Azure DevOps** and **GitHub Actions** for delivery, **Terraform** and **Kubernetes** for infrastructure, and security scanning built into every stage.

    Right now I'm an **Application Engineer at LENSEC**. I run application engines across Linux environments and own the CI/CD path from Test to UAT to Production.

    ```yaml
    based_in:   Cairo, Egypt
    clouds:     [ azure, aws ]
    certs:      AZ-400 (Expert) · AZ-104 · 3× AWS · Oracle
    principle:  "if it's not in git, it doesn't exist"
    ```

    <br/>

    ### `01` &nbsp;how I ship

    <img src="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/main/assets/pipeline.svg" width="100%" alt="commit → build → scan → test → uat → prod"/>

    <sub>Every release clears security and quality gates before it gets anywhere near production.</sub>

    <br/>

    ### `02` &nbsp;what I'm good at

    <table>
    <tr>
    <td width="50%" valign="top">

    <img src="https://img.shields.io/badge/-pipelines-0d1117?style=flat-square&labelColor=22d3ee" height="14"/>&nbsp; **Delivery**<br/>
    <sub>Azure DevOps & GitHub Actions — multi-stage, multi-environment, built to be boring in production. Set up an on-prem Azure DevOps Server for 30 users from scratch.</sub>

    </td>
    <td width="50%" valign="top">

    <img src="https://img.shields.io/badge/-platform-0d1117?style=flat-square&labelColor=a78bfa" height="14"/>&nbsp; **Cloud-native**<br/>
    <sub>EKS · Helm · Argo CD on Terraform-built AWS — Git is the source of truth, IRSA for least privilege.</sub>

    </td>
    </tr>
    <tr>
    <td width="50%" valign="top">

    <img src="https://img.shields.io/badge/-security-0d1117?style=flat-square&labelColor=3fb950" height="14"/>&nbsp; **Shift-left**<br/>
    <sub>Fortify · SonarQube · Trivy · Gitleaks · Vault — a gate, not an afterthought. Secrets never touch the repo.</sub>

    </td>
    <td width="50%" valign="top">

    <img src="https://img.shields.io/badge/-observe-0d1117?style=flat-square&labelColor=f78166" height="14"/>&nbsp; **Visibility**<br/>
    <sub>Prometheus · Grafana · Datadog · Azure Monitor · Log Analytics — alerts before incidents.</sub>

    </td>
    </tr>
    </table>

    <br/>

    ### `03` &nbsp;certified

    <a href="https://credly.com/users/3bdo7amouda"><img src="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/main/assets/certs.svg" width="100%" alt="AZ-400 · AZ-104 · AWS CloudOps · AWS SAA · AWS CCP · Oracle"/></a>

    <br/>

    ### `04` &nbsp;selected work

    #### ◆ &nbsp;[Cloud-Native DevSecOps Platform](https://github.com/3bdo7amouda/cloud-native-devops-platform) &nbsp;<sub>`flagship`</sub>

    A production-style platform running a microservices voting app on **AWS EKS**. Infrastructure, platform tooling and application delivery each have their own Azure DevOps pipeline, and Argo CD keeps the cluster in sync with Git.

    ```text
    infra     terraform ─► vpc · iam · eks · irsa · api gateway · cognito
    deliver   azure devops ─► helm charts ─► argo cd (gitops)
    secure    vault + external secrets · sonarqube · trivy · gitleaks
    observe   datadog
    ```

    <br/>

    | | project | what it proves | built with |
    |:-:|:--|:--|:--|
    | ◇ | **[Ultimate CI/CD Blueprint](https://github.com/3bdo7amouda?tab=repositories)** | <sub>Commit-to-cluster delivery across multiple environments, with policies and observability built in.</sub> | <sub>`jenkins` `nexus` `argo cd` `terraform` `ansible` `prometheus`</sub> |
    | ◇ | **[Jenkins → GitOps](https://github.com/3bdo7amouda?tab=repositories)** | <sub>Spring Boot builds analysed by SonarQube, containerised, and synced to Kubernetes by Argo CD.</sub> | <sub>`jenkins` `maven` `sonarqube` `docker` `argo cd`</sub> |
    | ◇ | **[Monitoring Stack as Code](https://github.com/3bdo7amouda?tab=repositories)** | <sub>One Ansible run deploys metrics, dashboards and alerting across a fleet of Linux servers.</sub> | <sub>`ansible` `prometheus` `grafana` `alertmanager` `node exporter`</sub> |

    <br/>

    ### `05` &nbsp;stack

    <img src="https://skillicons.dev/icons?i=azure,aws,kubernetes,docker,terraform,ansible,githubactions,jenkins,prometheus,grafana,linux,bash,python&theme=dark&perline=13" width="100%" alt="stack"/>

    | layer | tools |
    |:--|:--|
    | **cloud** | `aws` `ec2` `vpc` `iam` `s3` `eks` `api gateway` · `azure` `app service` `entra id` |
    | **iac** | `terraform` `ansible` `helm` |
    | **ci/cd** | `azure devops` `github actions` `gitlab ci` `jenkins` `argo cd` |
    | **runtime** | `docker` `kubernetes` `openshift` `rhel` `ubuntu` |
    | **security** | `fortify` `sonarqube` `trivy` `gitleaks` `vault` `external secrets` `cert-manager` |
    | **observability** | `prometheus` `grafana` `datadog` `azure monitor` `log analytics` |

    <br/>

    ### `06` &nbsp;git log --career

    <details open>
    <summary><b>Application Engineer</b> · LENSEC &nbsp;<sub><code>jun 2026 → now</code></sub></summary>
    <br/>

    - Set up an on-prem **Azure DevOps Server** for 30 users and migrated the existing project collections
    - Built the CI/CD pipeline that deploys to **Test → UAT → Production**
    - Added **Fortify** and **SonarQube** scans to the pipeline so security issues are caught before release
    - Deploy and troubleshoot microservices-based application engines across Linux environments

    </details>

    <details>
    <summary><b>Cloud Engineer</b> · LEVANTAR &nbsp;<sub><code>nov 2025 → jun 2026</code></sub></summary>
    <br/>

    - Ran Azure, Microsoft 365 and hybrid cloud infrastructure
    - Set up and enforced **Entra ID** identity and access policies
    - Shipped web apps to **App Service** and VMs with **GitHub Actions**
    - Monitored infrastructure, apps and logs with Azure Monitor and Log Analytics

    </details>

    <details>
    <summary><b>DevOps Engineer Intern</b> · NTI &nbsp;<sub><code>sep 2025 → feb 2026</code></sub></summary>
    <br/>

    - Linux administration on RHEL and Ubuntu, with automation in Bash, Python and Ansible
    - Containerised workloads with Docker, Kubernetes and Helm, plus SAST/DAST scanning

    </details>

    <details>
    <summary><b>DevOps Engineer Intern</b> · DEPI &nbsp;<sub><code>aug 2024 → apr 2025</code></sub></summary>
    <br/>

    - Provisioned cloud infrastructure with Terraform and Ansible
    - Deployed Prometheus and Grafana monitoring

    </details>

    <sub>🎓 B.Sc. Communication & Electrical Engineering · 2025</sub>

    <br/>

    ### `07` &nbsp;activity

    <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/output/github-snake.svg"/>
    <img src="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/output/github-snake-dark.svg" width="100%" alt="contribution snake"/>
    </picture>

    <img src="https://raw.githubusercontent.com/3bdo7amouda/3bdo7amouda/main/assets/divider.svg" width="100%" alt=""/>

    <div align="center">
    <sub><code>open to devops · platform · cloud roles</code> &nbsp;—&nbsp; 🇸🇦 KSA · 🇦🇪 UAE · remote</sub>
    </div>
