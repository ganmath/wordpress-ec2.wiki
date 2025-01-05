Here’s your updated **prompt** with the flexibility to change the **EC2 instance type** dynamically using **Terraform variables**:

---

**Modified Prompt (Spot Instance with Configurable Instance Type):**

---

"Please provide detailed steps to host my **Directus website on AWS using Terraform from scratch**, with everything (**Directus + MongoDB + FastAPI**) hosted on **one EC2 instance**. The EC2 instance should be a **Spot instance** to save costs, and I should be able to **change the instance type (default: t3.medium)** as needed via **Terraform variables**.  

I am using a **Windows laptop**, and I already have an **AWS account**. The solution should include instructions for:
- **EC2 setup (Spot Instance)**  
- **Security group configurations** to allow only necessary ports (Directus, MongoDB, FastAPI).
- **SSH key generation** (with a Windows-compatible approach) and referencing the keys properly to avoid unsupported arguments or missing directory errors.
  
The Terraform configuration should follow **best practices** and use **Docker Compose** to run **Directus, MongoDB, and FastAPI** on the same EC2 instance. Please include common **pitfalls**, **troubleshooting tips**, and guidance on how to validate and apply the Terraform configuration successfully."

---

### **Key Changes:**
1. Added flexibility to **change the instance type** (via `variables.tf`) with **t3.medium** as the default.
2. Retained the **Spot instance** requirement for cost efficiency.
3. Emphasized **Docker Compose** to simplify running multiple services (Directus, MongoDB, FastAPI) on the same EC2 instance.
4. Added security-related details (e.g., restricting open ports).

---

Would you like a **Terraform configuration example** with instance type flexibility, or any additional guidance?