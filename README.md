# SmartDrive

A mini Google Drive with built-in AI, deployed with **AWS + Terraform + Jenkins + Git**, for **$0**.

- Register / log in
- Upload, download and delete files (up to 10 MB)
- Share a file with another user, or create a public link
- **AI auto-tags**: photos are tagged by Amazon Rekognition ("Dog", "Beach"), and documents get key phrases from Amazon Comprehend ("invoice", "AWS")
- Search your files by name or AI tag

## Architecture

```mermaid
flowchart LR
  dev[ Developer] -- git push --> gh[(GitHub repo)]
  jenkins[Jenkins in Docker<br/>on laptop] -- polls every minute --> gh
  jenkins -- terraform apply --> vpc
  jenkins -- SSH deploy --> ec2
  user[ Users] -- HTTP :80 --> ec2

  subgraph aws[AWS us-east-1]
    subgraph vpc[VPC 10.0.0.0/16]
      subgraph pub[Public subnet 10.0.1.0/24]
        ec2[EC2 t3.micro<br/>Nginx → Gunicorn → Flask]
      end
      ep[S3 Gateway Endpoint]
    end
    s3[(Private S3 bucket<br/>files/ + db/users.json + db/files.json)]
    ai[Rekognition + Comprehend]
  end

  ec2 --> ep --> s3
  ec2 --> ai
```

| Tool | What it does in this project |
|---|---|
| **Git / GitHub** | Holds everything (app code, infrastructure, pipeline). A push to `main` is what triggers a deployment. |
| **Jenkins** | Runs the CI/CD pipeline on every push: **Test → Terraform → Deploy → Health check**. |
| **Terraform** | Creates all the AWS infrastructure from one file, [terraform/main.tf](terraform/main.tf). |
| **AWS** | **VPC** (network), **EC2** (web server: Nginx in front of Gunicorn running the Flask app), **S3** (all storage), **IAM** (permissions), **Rekognition + Comprehend** (AI). |

**Where data lives:** everything is in one private S3 bucket. Files are stored under `files/<owner>/…`. User accounts (with hashed passwords) are in `db/users.json`. File records (owner, AI tags, who it's shared with, public link) are in `db/files.json`. The bucket blocks all public access. Only the web server's IAM role can read it, through the S3 VPC endpoint, so file traffic never crosses the public internet.

## Repo layout

```
app/
  app.py             Flask app: auth, upload/download, sharing, search
  ai.py              AI auto-tagging (Rekognition / Comprehend)
  templates/         HTML pages (sign in, create account, file list)
  static/            style.css and app.js (upload, drag-and-drop, share panel)
  test_app.py        tests (run without AWS)
  requirements.txt
terraform/main.tf    ALL infrastructure: VPC, subnet, S3, IAM, EC2
jenkins/Dockerfile   Jenkins image with Python, SSH and Terraform installed
Jenkinsfile          the CI/CD pipeline
PRODUCT.md           who SmartDrive is for and what it does (product facts)
DESIGN.md            the visual design system: colours, type, components, rules
```

## One-time setup

You do these steps once. After that, every `git push` deploys automatically.

### 1. AWS account
1. Sign up at [aws.amazon.com](https://aws.amazon.com) and choose the **Free plan**. On the Free plan you can't be charged; usage comes out of free credits.
2. Go to **Billing → Budgets → Create budget**, choose the **Zero spend budget** template and enter your email. AWS will email you if anything ever costs money.

### 2. IAM user for Jenkins
1. Go to **IAM → Users → Create user**, name it `jenkins-deployer` and attach the policy `AdministratorAccess`.
2. Open the user, then go to **Security credentials → Create access key** and choose "Application running outside AWS".
3. Copy the **Access key ID** and **Secret access key**. You'll need them in step 5. Never commit them to git.

### 3. GitHub repo
Create an empty **public** repo called `smartdrive` on GitHub, then:
```bash
git remote add origin https://github.com/<your-username>/smartdrive.git
git push -u origin main
```

### 4. Start Jenkins (Docker Desktop must be running)
```bash
docker build -t smartdrive-jenkins jenkins/
docker run -d --name jenkins -p 8080:8080 -v jenkins_home:/var/jenkins_home --restart unless-stopped smartdrive-jenkins
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Open http://localhost:8080 and paste the password. Choose **Install suggested plugins**, then create your admin user.

### 5. Credentials and pipeline job
1. Go to **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**. Add two credentials of kind **Secret text**:

   | ID (type exactly) | Secret |
   |---|---|
   | `aws-access-key-id` | your Access key ID |
   | `aws-secret-access-key` | your Secret access key |

2. Go to **New Item**, name it `smartdrive`, choose **Pipeline** and click OK. In the **Pipeline** section, set:
   - Definition: **Pipeline script from SCM**
   - SCM: **Git**
   - Repository URL: your GitHub repo URL
   - Branch: `*/main`
   - Script Path: `Jenkinsfile`

   Click Save.

### 6. First build
Click **Build Now**. The first run takes about 5–8 minutes because it creates all the AWS resources. At the end, the console output shows:
```
SmartDrive is live at http://<server-ip>
```
This first build also switches on GitHub polling. From now on, **every push to `main` deploys automatically within about a minute.**

## Everyday workflow

```bash
git checkout -b my-change     # work on a branch
# ...edit code...
git commit -am "Describe the change"
git push -u origin my-change  # open a Pull Request on GitHub, then merge it into main
```
After the merge, Jenkins notices the new commit within a minute, then tests, deploys and health-checks it.

## Cost: why this is $0

| Resource | Free-tier status |
|---|---|
| 1 × EC2 `t3.micro` + public IP | Free-tier eligible (about $11/month of free credits on new accounts) |
| S3 (a few MB) | A fraction of a cent |
| VPC, subnet, internet gateway, S3 **Gateway** endpoint | Always free |
| Rekognition / Comprehend | Fractions of a cent per upload |
| Jenkins | Runs on your laptop, so free |

The design deliberately has **no NAT gateway, no load balancer, no database and no Elastic IP**, because those are what cost money.

**After the demo**, open the job and click **Build with Parameters**, tick **DESTROY** and click Build. Every AWS resource is deleted. You can bring it all back later by building again with DESTROY unticked.

## Run the tests locally

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r app/requirements.txt pytest
pytest app
```
The tests replace S3 and the AI with in-memory fakes, so they need no AWS account.

