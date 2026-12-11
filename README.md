Terraform Module to provision an AWS EC2 instance with the ubuntu ami and installed docker in it.

Not intended for production use. It is an example module.

It is just for showing how to create a publish module in Terraform Registry.

Usage:

```hc1
provider "aws" {
  region = "us-east-1"
}

module "docker_instance" {
    source = "sinemayk/terraform-aws-docker-installed-ec2/aws"
    key_name = "your_keyname without .pem"
}


