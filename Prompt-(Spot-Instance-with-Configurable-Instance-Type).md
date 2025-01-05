Here’s your **latest prompt** updated based on your requirements:

---

**Latest Prompt:**

"Please provide detailed steps to host my **Directus website on AWS using Terraform from scratch**, with everything (**Directus + MongoDB + FastAPI**) hosted on **one EC2 instance**. The EC2 instance should be a **Spot instance** to save costs, and I should be able to **change the instance type (default: t3.medium)** as needed via **Terraform variables**.

I am using a **Windows laptop**, and I already have an **AWS account**. The solution should include instructions for:
- **EC2 setup (Spot Instance)**  
- **Security group configurations** to allow only necessary ports for **Directus (8055)**, **MongoDB (27017)**, and **FastAPI (8000)**.
- **SSH key generation** (with a Windows-compatible approach) and referencing the keys properly to avoid unsupported arguments or missing directory errors.

The Terraform configuration should follow **best practices** and use **Docker Compose** to run **Directus, MongoDB, and FastAPI** on the same EC2 instance. Please include common **pitfalls**, **troubleshooting tips**, and guidance on how to validate and apply the Terraform configuration successfully.

Additionally, I should be able to customize my blog via the **Directus admin panel without any coding** for managing **collections, posts, and categories**. I should also be able to access **pre-built REST and GraphQL APIs** for content fetching and management in my Angular frontend. Finally, outline steps to extend the system later by introducing **FastAPI** for custom API logic when needed."

---

Let me know if you’d like me to provide a **Terraform script example** or Docker Compose configuration tailored for this setup!