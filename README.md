# GCP Terraform Lab: VPC Networking

This project covers the creation of a custom Virtual Private Cloud (VPC) in Google Cloud.

## Resources Created

1.  **VPC Network**: A custom mode VPC network.
2.  **Subnet**: A public subnet in the specified region.
3.  **Firewall Rules**: Rules to allow internal traffic and SSH access.

## Usage

1.  **Authenticate**:
    ```bash
    gcloud auth application-default login
    ```

2.  **Initialize**:
    ```bash
    terraform init
    ```

3.  **Plan**:
    ```bash
    terraform plan -var="project_id=YOUR_PROJECT_ID"
    ```

4.  **Apply**:
    ```bash
    terraform apply -var="project_id=YOUR_PROJECT_ID"
    ```
