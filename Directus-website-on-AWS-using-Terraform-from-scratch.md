Here is a **detailed guide** on how to host your **Directus website on AWS using Terraform from scratch**, based on your requirements:

---

## **Step 1: Prepare Your Local System**

### **1.1 Install Dependencies:**
   - Install **Terraform**: [[Download Terraform](https://www.terraform.io/downloads)](https://www.terraform.io/downloads)
   - Install **AWS CLI**: [[Download AWS CLI](https://aws.amazon.com/cli/)](https://aws.amazon.com/cli/)
   - Install **Docker Desktop**: [[Download Docker](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/)
   - Install **Git Bash (for Windows)**: Helps with Linux-style commands for SSH and key generation.

---

## **Step 2: SSH Key Generation (Windows-Compatible)**

1. **Open Command Prompt / Git Bash**:
   ```bash
   ssh-keygen -t rsa -b 4096 -C "your_email@example.com" -f ~/.ssh/id_rsa
   ```
2. Save the key in the default location (`~/.ssh/id_rsa`), and it will generate:
   - **Private key:** `~/.ssh/id_rsa`
   - **Public key:** `~/.ssh/id_rsa.pub`
3. **Copy the public key**:
   ```bash
   cat ~/.ssh/id_rsa.pub
   ```

---

## **Step 3: Terraform Configuration**

### **3.1 Directory Structure**

```bash
directus-terraform-setup/
├── main.tf
├── variables.tf
├── outputs.tf
└── docker-compose.yml
```

---

### **3.2 Terraform Configuration Files**

---

### **`main.tf` (Main Terraform File)**

```hcl
provider "aws" {
  region = var.aws_region
}

resource "aws_key_pair" "blog_key" {
  key_name   = "blog-ssh-key"
  public_key = file(var.ssh_public_key)
}

resource "aws_security_group" "blog_sg" {
  name_prefix = "directus-sg"

  ingress = [
    {
      from_port   = 8055
      to_port     = 8055
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    },
    {
      from_port   = 27017
      to_port     = 27017
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    },
    {
      from_port   = 8000
      to_port     = 8000
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    },
    {
      from_port   = 22
      to_port     = 22
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  ]
}

resource "aws_instance" "directus_spot_instance" {
  ami           = "ami-0c02fb55956c7d316"  # Amazon Linux 2
  instance_type = var.instance_type
  key_name      = aws_key_pair.blog_key.key_name
  spot_price    = var.spot_price
  security_groups = [aws_security_group.blog_sg.name]

  root_block_device {
    volume_size = 30
  }

  user_data = <<-EOT
              #!/bin/bash
              yum update -y
              amazon-linux-extras enable docker
              yum install -y docker
              systemctl start docker
              systemctl enable docker
              curl -L "https://github.com/docker/compose/releases/download/v2.3.3/docker-compose-linux-x86_64" -o /usr/local/bin/docker-compose
              chmod +x /usr/local/bin/docker-compose
              mkdir /directus
              cd /directus
              echo '${file("docker-compose.yml")}' > docker-compose.yml
              docker-compose up -d
              EOT

  tags = {
    Name = "Directus-Spot-Instance"
  }
}
```

---

### **`variables.tf` (Terraform Variables)**

```hcl
variable "aws_region" {
  default = "us-east-1"
}

variable "instance_type" {
  default = "t3.medium"
}

variable "spot_price" {
  default = "0.04"  # Adjust based on the spot price market
}

variable "ssh_public_key" {
  default = "~/.ssh/id_rsa.pub"
}
```

---

### **`outputs.tf` (Outputs)**

```hcl
output "ec2_public_ip" {
  description = "The public IP of the EC2 instance"
  value       = aws_instance.directus_spot_instance.public_ip
}
```

---

### **Step 4: Docker Compose Configuration (`docker-compose.yml`)**

```yaml
version: '3.8'
services:
  directus:
    image: directus/directus:latest
    ports:
      - "8055:8055"
    environment:
      DATABASE_CLIENT: mongodb
      DATABASE_HOST: mongodb
      DATABASE_PORT: 27017
      DATABASE_NAME: blogdb
      ADMIN_EMAIL: admin@example.com
      ADMIN_PASSWORD: admin123
    depends_on:
      - mongodb

  mongodb:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

  fastapi:
    build: ./fastapi
    ports:
      - "8000:8000"

volumes:
  mongo-data:
```

---

## **Step 5: Apply Terraform**

1. **Initialize Terraform**:
   ```bash
   terraform init
   ```

2. **Validate Configuration**:
   ```bash
   terraform validate
   ```

3. **Apply Terraform**:
   ```bash
   terraform apply
   ```
   - Confirm with `yes` when prompted.

4. **Get the Public IP:**
   After the Terraform command completes, you’ll see the **EC2 public IP** in the output.

---

## **Step 6: Access Your Directus Admin Panel**

1. Open your browser and visit:
   ```
   http://<EC2_PUBLIC_IP>:8055
   ```
2. Log in with:
   - **Email:** `admin@example.com`
   - **Password:** `admin123`

---

## **Step 7: Customizing Your Blog Without Coding**

- **Collections:**
  - Create a collection called `posts` with fields like `title`, `content`, `author`, and `published_date`.
- **Categories and Tags:**
  - Create additional collections for categories or tags if needed.
- **Upload Media:**
  - Directus allows you to upload images and videos easily.
- **Permissions:**
  - Define roles for **Admins**, **Editors**, and **Viewers**.

---

## **Step 8: Add FastAPI (Custom Logic Later)**

- The FastAPI service is already part of the **Docker Compose** file.
- You can add your Python FastAPI code in the `./fastapi` directory:
  - Example (`main.py`):
    ```python
    from fastapi import FastAPI

    app = FastAPI()

    @app.get("/custom-endpoint")
    async def custom_logic():
        return {"message": "Hello from FastAPI!"}
    ```
  - Rebuild FastAPI:
    ```bash
    docker-compose up -d --build
    ```

---

## **Common Pitfalls and Troubleshooting:**

1. **Spot Instance Termination:**
   - If your spot instance is terminated, re-run `terraform apply` to recreate it.
   - Consider using **Elastic IP** to retain the same IP.

2. **SSH Key Errors (Windows):**
   - Ensure the private key path is correct:
     ```bash
     ssh -i C:\path\to\id_rsa.pem ec2-user@<EC2_PUBLIC_IP>
     ```

3. **Port Accessibility Issues:**
   - Check the security group configuration if the Directus or MongoDB ports are inaccessible.

---

## **Cost-Saving Tips:**
- Use **Spot Instances** for reduced cost but be aware of instance interruptions.
- Monitor usage using **AWS Cost Explorer**.

---

Let me know if you’d like additional help with **Terraform templates, FastAPI customization, or Docker Compose improvements!**