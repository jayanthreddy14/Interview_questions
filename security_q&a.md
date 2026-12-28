Top 40 DevOps Security Interview Questions and Answers (5 Years Experience)

For a 5-year DevOps interview, you should be comfortable explaining security concepts, how you implement them in production, and how you troubleshoot security incidents.

Interviewers may focus on AWS security, Linux, Jenkins, Docker, Kubernetes, Terraform, secrets management, and DevSecOps.

Below are 40 important questions with clear answers and practical examples.

1. Basic Security and DevSecOps
Q1. What is DevSecOps?

Answer:

DevSecOps means integrating security into every stage of the DevOps lifecycle instead of checking security only before production deployment.

For example, in a Jenkins pipeline:

Developer pushes code to Git.
SonarQube performs static code analysis.
Dependency scanning identifies vulnerable libraries.
Trivy scans the Docker image.
Jenkins builds and publishes the approved image.
Kubernetes deploys the application.
Monitoring tools detect suspicious activity.

Interview answer:

"DevSecOps is the practice of integrating automated security checks throughout the CI/CD pipeline. We use tools such as SonarQube, Trivy, and secrets scanners to identify security issues before applications reach production."

Q2. What is the difference between DevOps and DevSecOps?
DevOps	DevSecOps
Focuses on development and operations	Includes security throughout development and operations
Automates builds, testing, and deployments	Also automates security testing
Prioritizes speed and reliability	Prioritizes speed, reliability, and security
Security may be handled separately	Security is integrated into the delivery process

Example:

DevOps pipeline:

Git → Jenkins → Docker → Kubernetes

DevSecOps pipeline:

Git → Security Scans → Jenkins Build → Image Scan → Kubernetes

Q3. What is the principle of least privilege?

Answer:

Least privilege means granting users, applications, and services only the permissions necessary to perform their tasks.

Example:

Suppose an EC2 application only needs to read files from one S3 bucket.

Instead of granting:

{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}


Grant:

{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-app-bucket/*"
}


Now the application can only read objects from that bucket.

Production practice: Apply least privilege to IAM roles, Jenkins credentials, Kubernetes RBAC, and database accounts.

Q4. What is the difference between authentication and authorization?

Authentication: Verifies who you are.

Authorization: Determines what you are allowed to do.

Example:

A developer logs in to AWS using SSO.

Authentication verifies the developer's identity.
Authorization determines whether the developer can create EC2 instances or delete S3 buckets.

Remember:

Authentication = Who are you?

Authorization = What can you access?

Q5. What is the difference between vulnerability, threat, and risk?

Vulnerability: A weakness in a system.

Threat: Something capable of exploiting that weakness.

Risk: The potential impact and likelihood of exploitation.

Example:

Vulnerability: An EC2 instance has an outdated application.
Threat: An attacker attempts to exploit the application.
Risk: Unauthorized access or data exposure.
2. AWS Security Interview Questions
Q6. How do you secure an AWS environment in production?

Answer:

I would implement multiple layers of security.

IAM: Apply least-privilege permissions.
MFA: Enable multifactor authentication.
VPC: Place application and database servers in private subnets.
Security Groups: Allow only required traffic.
KMS: Encrypt sensitive data.
CloudTrail: Record AWS API activity.
GuardDuty: Detect suspicious activity.
AWS Config: Monitor configuration compliance.
Secrets Manager: Store application credentials securely.
SSM: Manage EC2 instances without exposing SSH ports where possible.

AWS recommends temporary credentials, MFA, least privilege, and regular access reviews.

Q7. What is the difference between IAM users, roles, and policies?

IAM User:

An identity created within an AWS account.

IAM Role:

An identity that can be assumed by authorized users or services to obtain temporary credentials.

IAM Policy:

A JSON document defining permissions.

Example:

An EC2 application needs to access S3.

Production approach:

Create an IAM policy granting access to the required bucket.
Create an IAM role with an EC2 trust policy.
Attach the permissions policy to the role.
Associate the role with the EC2 instance through an instance profile.

The application obtains temporary credentials without storing permanent AWS keys.

Q8. What is the difference between Security Groups and Network ACLs?
Security Group	Network ACL
Operates at the network interface level	Operates at the subnet level
Stateful	Stateless
Supports allow rules	Supports allow and deny rules
Return traffic is automatically permitted for allowed connections	Return traffic must be explicitly permitted by rules
Evaluates rules collectively	Evaluates numbered rules in order

Example:

For a web application:

ALB security group allows HTTPS from users.
Application security group allows traffic from the ALB.
Database security group allows database traffic only from the application security group.
Q9. How do you secure an S3 bucket?

Answer:

For production S3 buckets:

Enable S3 Block Public Access unless public access is explicitly required.
Use least-privilege IAM and bucket policies.
Enable encryption.
Enable versioning where appropriate.
Enable access logging or CloudTrail data events when required.
Restrict access using VPC endpoints and policy conditions where appropriate.
Use IAM Access Analyzer to identify unintended access.

Scenario:

If an S3 bucket contains Terraform state files, only authorized Terraform execution roles should have access.

Q10. What is AWS KMS?

Answer:

AWS Key Management Service helps create and manage cryptographic keys used to protect data.

Example:

We can use KMS keys to encrypt:

S3 objects
EBS volumes
RDS databases
Application secrets

Interview point:

KMS manages encryption keys, while services such as S3 and EBS use those keys to encrypt stored data.

Q11. What is the difference between AWS CloudTrail, CloudWatch, and GuardDuty?
Service	Purpose
CloudTrail	Records AWS account and API activity
CloudWatch	Collects metrics, logs, and alarms
GuardDuty	Detects potentially malicious or unauthorized activity

Production example:

Suppose someone modifies an IAM policy unexpectedly.

CloudTrail helps investigate the API activity.
CloudWatch can trigger alerts based on configured monitoring.
GuardDuty may identify related suspicious behavior if it matches supported detection types.
Q12. What happens if AWS access keys are exposed on GitHub?

Answer:

I would treat this as a security incident.

Steps:

Immediately disable or revoke the exposed credentials.
Identify the affected IAM identity.
Review CloudTrail for suspicious activity.
Check for unauthorized resources or changes.
Replace the credentials if still required.
Remove the exposed secret from the repository and relevant history.
Implement secrets scanning.
Prefer IAM roles and temporary credentials to avoid long-lived keys.

Important: Deleting a key from GitHub does not make it safe to reuse.

3. Jenkins and CI/CD Security
Q13. How do you secure Jenkins in production?

Answer:

I would secure Jenkins at multiple levels:

Integrate Jenkins with centralized authentication.
Configure role-based authorization.
Restrict administrative access.
Store secrets using Jenkins Credentials.
Use HTTPS.
Regularly update Jenkins and plugins.
Isolate build agents.
Restrict access to production deployment credentials.
Enable audit logging.
Scan source code, dependencies, and container images.

OWASP highlights credential exposure, excessive pipeline privileges, dependency compromise, and insecure pipeline execution as major CI/CD risks.

Q14. How do you store passwords securely in Jenkins?

Answer:

We should never hardcode passwords or tokens in Jenkinsfiles.

Instead, store them in Jenkins Credentials and reference them by credential ID.

Example:

pipeline {
    agent any

    stages {
        stage('Use Credentials') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" |
                        docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }
    }
}


Explanation:

Credentials are retrieved at runtime.
Passwords are not hardcoded.
--password-stdin avoids placing the password in the command arguments.
set +x prevents shell command tracing.

Production note: Credentials masking is not a complete security boundary. Only trusted code should receive secrets.

Q15. What security scanning tools do you use in CI/CD?

Answer:

Different tools identify different security problems.

Tool	Purpose
SonarQube	Static code analysis and security findings
Trivy	Container, filesystem, and dependency vulnerability scanning
Gitleaks	Detects exposed secrets
Checkov	Infrastructure-as-code security scanning
OWASP Dependency-Check	Detects known vulnerable dependencies
ZAP	Dynamic application security testing

Example pipeline:

Checkout code.
Run Gitleaks.
Run SonarQube.
Scan dependencies.
Build Docker image.
Run Trivy image scan.
Push approved image.
Deploy application.
Q16. What is the difference between SAST, DAST, and SCA?

SAST: Static Application Security Testing

Analyzes application code without running the application.

Example: SonarQube.

DAST: Dynamic Application Security Testing

Tests a running application for security weaknesses.

Example: OWASP ZAP.

SCA: Software Composition Analysis

Identifies dependencies and known vulnerabilities in third-party components.

Example: OWASP Dependency-Check.

Interview answer:

"SAST checks source code, DAST checks running applications, and SCA checks third-party dependencies."

Q17. How do you stop a Jenkins pipeline when Trivy finds critical vulnerabilities?

Answer:

We can configure Trivy to return a nonzero exit code when matching vulnerabilities are found.

stage('Trivy Image Scan') {
    steps {
        sh '''
            trivy image \
              --severity HIGH,CRITICAL \
              --exit-code 1 \
              --ignore-unfixed \
              myapp:${BUILD_NUMBER}
        '''
    }
}


Explanation:

--severity HIGH,CRITICAL: Filters findings by severity.
--exit-code 1: Returns failure when matching findings exist.
--ignore-unfixed: Excludes vulnerabilities without available fixes.

Important: With --ignore-unfixed, some critical vulnerabilities will not fail the pipeline. Remove this option if your policy requires blocking all detected critical vulnerabilities.

Q18. What is a SonarQube Quality Gate?

Answer:

A Quality Gate defines conditions that code must satisfy before progressing through the delivery pipeline.

It may include conditions related to:

Reliability
Security
Maintainability
Test coverage
Duplicated code

Jenkins example:

stage('Quality Gate') {
    steps {
        timeout(time: 10, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}


Explanation:

If the Quality Gate fails, Jenkins stops the pipeline.

Prerequisite: Configure the SonarQube integration and webhook correctly.

4. Docker Security Interview Questions
Q19. How do you secure Docker containers?

Answer:

My recommended production practices are:

Use trusted base images.
Use minimal images.
Avoid running applications as root.
Scan images with Trivy.
Remove unnecessary packages.
Avoid privileged containers.
Never store secrets in Dockerfiles.
Use resource limits.
Keep images updated.
Use image signing and verification where required.
Q20. Why should containers not run as root?

Answer:

Running containers as root increases the potential impact of a container compromise.

If an attacker exploits the application, elevated privileges may make further compromise easier.

Dockerfile example:

FROM eclipse-temurin:21-jre

WORKDIR /app

RUN groupadd -r appgroup && \
    useradd -r -g appgroup appuser

COPY --chown=appuser:appgroup app.jar app.jar

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]


Explanation:

The application runs using a dedicated non-root user.

Production note: Verify the application can write to any directories it requires.

Q21. How do you scan Docker images for vulnerabilities?

Answer:

We can use Trivy.

trivy image nginx:latest


Scan high and critical vulnerabilities:

trivy image --severity HIGH,CRITICAL nginx:latest


Fail on matching vulnerabilities:

trivy image --severity HIGH,CRITICAL --exit-code 1 nginx:latest


Interview answer:

"Before pushing images to our production registry, we scan them for known vulnerabilities. Images that violate our security policy are blocked from deployment."

Q22. How do you prevent secrets from being exposed in Docker images?

Answer:

Never include passwords, tokens, or private keys in:

Dockerfiles
Image layers
Source code copied into images
Build arguments used for secrets

Instead:

Use runtime secret injection.
Use Kubernetes Secrets or an external secrets manager.
Use Docker BuildKit secret mounts for build-time secrets.
Restrict access to secret values.

Important: Removing a secret in a later Docker layer does not reliably remove it from earlier image layers.

5. Kubernetes Security Interview Questions
Q23. How do you secure a Kubernetes cluster in production?

Answer:

I would implement:

RBAC for access control.
NetworkPolicies for pod communication.
Pod Security Admission.
Non-root containers.
Secrets encryption at rest.
Secure Kubernetes API access.
Image vulnerability scanning.
Audit logging.
Regular Kubernetes and node patching.
Workload identity and restricted service accounts.

These controls align with the Kubernetes security checklist.

Q24. What is RBAC in Kubernetes?

Answer:

RBAC stands for Role-Based Access Control.

It determines which users or service accounts can perform specific operations on Kubernetes resources.

Four important objects:

Role
RoleBinding
ClusterRole
ClusterRoleBinding

Example:

Allow a developer to view Pods in the dev namespace.

apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]


Bind the role:

apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: dev
subjects:
  - kind: User
    name: developer1
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io


Result:

The developer can view Pods in dev but cannot delete them through this permission.

Q25. What is NetworkPolicy in Kubernetes?

Answer:

NetworkPolicy controls which network connections are allowed to and from selected Pods.

Example scenario:

We have:

Frontend
Backend
Database

The database should accept connections only from the backend.

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 5432


Explanation:

This policy restricts incoming database traffic to Pods labeled app: backend in the same namespace, on TCP port 5432.

Important: The cluster's CNI plugin must support NetworkPolicy enforcement.

Q26. What is Pod Security Admission?

Answer:

Pod Security Admission is a Kubernetes mechanism that can enforce Pod Security Standards.

Three security levels:

Level	Description
Privileged	Allows highly privileged workloads
Baseline	Prevents known privilege escalation patterns
Restricted	Applies stricter workload security requirements

For normal production applications, the Restricted profile is a strong starting point where workloads support it.

Example:

kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted


This configures the namespace to reject Pods that violate the Restricted policy.

Test compatibility before enforcing it in production.

Q27. How do you secure Kubernetes Secrets?

Answer:

Kubernetes Secrets store sensitive information such as passwords, tokens, and certificates.

However, base64 encoding is not encryption.

Production practices:

Enable encryption at rest.
Restrict Secret access using RBAC.
Avoid committing plaintext secrets to Git.
Use external secret managers when appropriate.
Rotate secrets.
Avoid exposing secrets in application logs.

Example:

An application running in EKS can retrieve a database password from AWS Secrets Manager using an appropriately authorized workload identity.

Q28. What is the difference between Kubernetes RBAC and NetworkPolicy?

RBAC:

Controls access to the Kubernetes API.

NetworkPolicy:

Controls network traffic between Pods and other network endpoints.

Example:

RBAC prevents unauthorized users from deleting Deployments.
NetworkPolicy prevents unauthorized Pods from connecting to a database.

Both are required because they protect different things.

Q29. How do you secure an AWS EKS cluster?

Answer:

My production security approach includes:

Restrict access to the EKS API endpoint.
Configure EKS access entries and Kubernetes RBAC appropriately.
Use EKS Pod Identity or IRSA for AWS permissions.
Restrict worker node security groups.
Use private subnets for worker nodes where appropriate.
Encrypt sensitive data.
Enable control plane logging.
Apply NetworkPolicies.
Scan container images.
Keep EKS and node groups updated.

Interview point:

"An EKS cluster needs security at both AWS and Kubernetes levels. AWS IAM controls AWS resource permissions, while Kubernetes authorization controls operations inside the cluster."

6. Terraform Security Interview Questions
Q30. How do you secure Terraform in production?

Answer:

I follow these practices:

Use an encrypted remote backend.
Restrict access to Terraform state.
Enable state locking.
Never commit state files to Git.
Use IAM roles instead of hardcoded AWS credentials.
Scan Terraform code using Checkov or similar tools.
Review Terraform plans before applying.
Restrict production apply permissions.
Use separate state files for environments.
Enable audit logging.

Important: Terraform state can contain sensitive values, even when variables are marked sensitive.

Q31. How do you protect Terraform state files?

Answer:

For an AWS environment, I would use:

S3 remote backend
Encryption at rest
IAM access restrictions
S3 versioning
State locking
Logging and monitoring

Example:

terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "prod/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}


Explanation:

bucket: Stores Terraform state.
key: Defines the state file location.
encrypt: Requests S3 server-side encryption.
use_lockfile: Enables S3-based state locking.

Note: The bucket must already exist, and the Terraform execution identity needs appropriate S3 permissions.

Q32. Does sensitive = true encrypt Terraform variables?

Answer: No.

Consider:

variable "db_password" {
  type      = string
  sensitive = true
}


This prevents Terraform from displaying the password in ordinary CLI output.

However, it does not automatically encrypt the value in Terraform state.

Production approach:

Protect state storage.
Restrict state access.
Avoid persistent secrets where possible.
Use supported ephemeral values or write-only arguments when applicable.

HashiCorp explicitly distinguishes hiding sensitive output from preventing secrets from being stored.

7. Linux and Network Security
Q33. How do you secure Linux servers in production?

Answer:

My Linux hardening checklist includes:

Disable unnecessary services.
Apply security patches.
Restrict SSH access.
Prefer SSH keys or centralized identity-based access.
Disable direct root SSH login.
Configure firewalls.
Use least-privilege sudo access.
Monitor authentication logs.
Configure audit logging.
Use SELinux or AppArmor where supported.

Useful commands:

Check listening ports:

ss -tulnp


Check running services:

systemctl list-units --type=service --state=running


Check failed SSH attempts on systems using systemd journal:

journalctl -u sshd


On some distributions, the service is named ssh instead of sshd.

Q34. What is the difference between SSL and TLS?

Answer:

SSL and TLS are protocols designed to secure network communication.

TLS is the modern successor to SSL.

Example:

When a user accesses:

https://example.com


TLS helps provide:

Encryption
Server authentication
Data integrity

Production practice:

Use supported modern TLS configurations and avoid obsolete SSL protocols.

Q35. How do you secure SSH access to production servers?

Answer:

I would:

Restrict access to authorized administrators.
Prefer SSH key-based or centrally managed authentication.
Disable direct root login.
Restrict SSH exposure using firewalls and security groups.
Monitor login attempts.
Remove access when employees leave.
Prefer AWS Systems Manager Session Manager where appropriate.

Example configuration:

PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no


Before disabling password authentication, verify that authorized key-based access works.

8. Scenario-Based Security Interview Questions

These are particularly important for experienced DevOps candidates.

Q36. Your Jenkins pipeline detects a critical vulnerability. What will you do?

Answer:

First, I would identify the affected package or image layer and determine whether the finding violates our release policy.

My approach:

Review the vulnerability report.
Identify the affected dependency or base image.
Check whether a fixed version is available.
Coordinate remediation with developers.
Rebuild the application or image.
Run the security scan again.
Allow deployment only after meeting the security policy.

If there is no fix, I would escalate for documented risk assessment and approved mitigation rather than silently bypassing the scan.

Q37. Someone accidentally exposes port 22 to 0.0.0.0/0 in production. What will you do?

Answer:

I would treat it as a security misconfiguration.

Steps:

Identify the affected security group.
Remove the unrestricted SSH rule.
Restore access through an approved administrative network or Session Manager.
Review relevant connection and authentication logs.
Check for suspicious login activity.
Identify how the configuration changed.
Add preventive checks in Terraform and CI/CD.

Prevention:

Use IaC scanning tools to flag overly permissive security group rules before deployment.

Q38. A Kubernetes Pod is running as root. How do you fix it?

Answer:

First, determine whether the application requires root privileges.

For a normal application, configure a non-root security context.

securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  runAsGroup: 10001
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL


Explanation:

runAsNonRoot: Requires a non-root process.
runAsUser: Specifies the user ID.
runAsGroup: Specifies the group ID.
allowPrivilegeEscalation: Prevents privilege escalation.
capabilities.drop: Removes Linux capabilities.

For production, I would also verify filesystem permissions and application compatibility.

Kubernetes recommends non-root execution and restricting container privileges.

Q39. Your production application credentials are leaked. How will you respond?

Answer:

I would follow the incident response process.

Step 1: Containment

Revoke or rotate compromised credentials and restrict affected access.

Step 2: Investigation

Review authentication logs, audit events, and suspicious activity.

Step 3: Remediation

Remove the exposure, update affected services, and close the underlying security weakness.

Step 4: Recovery

Verify application functionality using replacement credentials.

Step 5: Prevention

Implement secrets scanning, credential rotation procedures, and access controls.

Interview point:

"Credential rotation alone is not sufficient. We must also investigate whether the credentials were misused."

Q40. How would you design a secure CI/CD pipeline for 20 microservices deployed to EKS?

Answer:

For a production environment containing multiple Java microservices, I would implement a standardized DevSecOps pipeline.

Architecture:

Git: Developers raise pull requests with mandatory reviews.
Secrets scanning: Detect exposed passwords and tokens.
SonarQube: Analyze code quality and security.
Dependency scanning: Identify vulnerable Java dependencies.
Maven: Build and test applications.
Docker: Build container images.
Trivy: Scan container images.
ECR: Store approved container images.
Image signing: Sign and verify release artifacts.
Terraform: Provision AWS infrastructure.
Argo CD: Deploy approved versions through GitOps.
EKS: Run applications with RBAC, network isolation, and workload identities.
Monitoring: Collect application, infrastructure, and security telemetry.

Security controls:

Separate development, staging, and production access.
Use temporary credentials for pipelines.
Protect production deployments with approval policies.
Restrict Jenkins agents and service accounts.
Scan images before promotion.
Promote immutable image digests between environments.
Audit deployment and infrastructure changes.

OWASP recommends securing pipeline identities, credentials, dependencies, runners, and artifact integrity.

Interview-ready answer:

"For a microservices-based production environment, I would implement security at every stage of CI/CD. Developers submit code through protected branches. Jenkins performs static analysis, dependency scanning, and container image scanning. Only approved artifacts are pushed to ECR. Argo CD deploys the approved image versions into EKS. At the infrastructure level, we enforce IAM least privilege, Kubernetes RBAC, NetworkPolicies, secrets management, and centralized monitoring."

Most Important Questions to Prepare First

If you have limited preparation time, prioritize these 15 questions.

Priority	Interview question
⭐⭐⭐	How do you secure Jenkins in production?
⭐⭐⭐	How do you implement DevSecOps in CI/CD?
⭐⭐⭐	What is SAST vs DAST vs SCA?
⭐⭐⭐	How do you secure Docker images?
⭐⭐⭐	How do you secure Kubernetes clusters?
⭐⭐⭐	Explain Kubernetes RBAC with an example.
⭐⭐⭐	What is Kubernetes NetworkPolicy?
⭐⭐⭐	How do you manage secrets in production?
⭐⭐⭐	How do you secure AWS IAM?
⭐⭐⭐	How do you protect Terraform state?
⭐⭐⭐	What happens when AWS credentials are leaked?
⭐⭐⭐	How do you secure EKS?
⭐⭐	How do you secure Linux servers?
⭐⭐	What is least privilege?
⭐⭐	How do you respond to critical vulnerabilities?
Final Interview Tip

For a 5-year DevOps security interview, avoid answering only with definitions.

Structure your answers around four points:

What is it?
Why is it required?
How is it implemented in production?
What happens when something goes wrong?

For example, if the interviewer asks about Kubernetes security, explain not just RBAC and NetworkPolicies, but also how you verify permissions, detect misconfigurations, and investigate security incidents.

That is what makes an answer sound practical and experience-oriented.