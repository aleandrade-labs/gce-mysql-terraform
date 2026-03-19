# Terraform GCE with MySQL

This Terraform project creates a Google Compute Engine (GCE) instance and installs MySQL using a startup script.

## Prerequisites

-   [Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) installed
-   A [Google Cloud Platform (GCP)](https://cloud.google.com/) project
-   [gcloud CLI](https://cloud.google.com/sdk/docs/install) installed and authenticated

## Deployment

1.  **Clone this repository:**
    ```bash
    git clone <repository_url>
    cd <repository_name>
    ```

2.  **Create a `terraform.tfvars` file:**
    Create a file named `terraform.tfvars` and add the following content, replacing `<YOUR_PROJECT_ID>` with your GCP project ID:
    ```terraform
    project_id = "<YOUR_PROJECT_ID>"
    ```

3.  **Initialize Terraform:**
    ```bash
    terraform init
    ```

4.  **Apply the Terraform configuration:**
    ```bash
    terraform apply
    ```
    This will show you a plan of the resources that will be created. Type `yes` to confirm and create the resources.

5.  **Connect to MySQL:**
    Once the instance is created, you can SSH into it and connect to the MySQL server:
    ```bash
    gcloud compute ssh mysql-instance --project <YOUR_PROJECT_ID> --zone <YOUR_ZONE>
    sudo mysql
    ```

## Cleanup

To destroy the resources created by this project, run:
```bash
terraform destroy
```
