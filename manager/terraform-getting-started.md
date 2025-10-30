# Getting Started with Terraform

Terraform lets you define and provision infrastructure as code (IaC). In this guide, you'll learn how to configure, provision, and destroy resources with Terraform.

## Prerequisites

Make sure you have [Docker](https://docs.docker.com/desktop/) installed and running on your local machine.

To install Terraform, [download the binary](https://www.terraform.io/downloads.html) for your platform.

## Configure Terraform

Create a new directory on your local machine.

```shell
$ mkdir terraform-demo
$ cd terraform-demo
```

Create a file for your Terraform configuration code.

```shell
$ touch main.tf
```

Copy the following into `main.tf`.

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}
provider "docker" {
    host = "unix:///var/run/docker.sock"
}
resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "training"
  ports {
    internal = 80
    external = 80
  }
}
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```

## Initialize Terraform

Initialize Terraform with the `init` command to install the Docker provider.

```shell
$ terraform init
Initializing the backend...
Initializing provider plugins...
- Finding latest version of kreuzwerker/docker...
- Installing kreuzwerker/docker v3.6.2...
- Installed kreuzwerker/docker v3.6.2 (self-signed, key ID BD080C4571C6104C)
Partner and community providers are signed by their developers.
If you'd like to know more about provider signing, you can read about it here:
https://developer.hashicorp.com/terraform/cli/plugins/signing
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
```

## Provision Terraform Resources

Now provision the resource with the `apply` command, which can take a few minutes.

```shell
$ terraform apply -auto-approve

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # docker_container.nginx will be created
  + resource "docker_container" "nginx" {
      + attach                                      = false
      + bridge                                      = (known after apply)
      + command                                     = (known after apply)
      + container_logs                              = (known after apply)
      + container_read_refresh_timeout_milliseconds = 15000
      + entrypoint                                  = (known after apply)
      + env                                         = (known after apply)
      + exit_code                                   = (known after apply)
      + hostname                                    = (known after apply)
      + id                                          = (known after apply)
      + image                                       = "nginx:latest"
      + init                                        = (known after apply)
      + ipc_mode                                    = (known after apply)
      + log_driver                                  = (known after apply)
      + logs                                        = false
      + must_run                                    = true
      + name                                        = "training"
      + network_data                                = (known after apply)
      + network_mode                                = "bridge"
      + read_only                                   = false
      + remove_volumes                              = true
      + restart                                     = "no"
      + rm                                          = false
      + runtime                                     = (known after apply)
      + security_opts                               = (known after apply)
      + shm_size                                    = (known after apply)
      + start                                       = true
      + stdin_open                                  = false
      + stop_signal                                 = (known after apply)
      + stop_timeout                                = (known after apply)
      + tty                                         = false
      + wait                                        = false
      + wait_timeout                                = 60

      + healthcheck (known after apply)

      + labels (known after apply)

      + ports {
          + external = 80
          + internal = 80
          + ip       = "0.0.0.0"
          + protocol = "tcp"
        }
    }

  # docker_image.nginx will be created
  + resource "docker_image" "nginx" {
      + id          = (known after apply)
      + image_id    = (known after apply)
      + name        = "nginx:latest"
      + repo_digest = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.
docker_image.nginx: Creating...
docker_image.nginx: Creation complete after 4s [id=sha256:f547e3d0d5d02f7009737b284abc87d808e4252b42dceea361811e9fc606287fnginx:latest]
docker_container.nginx: Creating...
docker_container.nginx: Creation complete after 0s [id=0531c9d02a2131b73505a49bb162dd5ac887bc33a4be9c3d8beffa1afa56bd83]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

Your provisioned nginx resource is ready to use. Visit http://localhost/ in your browser to verify everything is working correctly.

## Destroy Provisioned Resources

Destroy the infrastructure with the `destroy` command.

```shell
$ terraform destroy -auto-approve

docker_image.nginx: Refreshing state... [id=sha256:f547e3d0d5d02f7009737b284abc87d808e4252b42dceea361811e9fc606287fnginx:latest]
docker_container.nginx: Refreshing state... [id=0531c9d02a2131b73505a49bb162dd5ac887bc33a4be9c3d8beffa1afa56bd83]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # docker_container.nginx will be destroyed
  - resource "docker_container" "nginx" {
      - attach                                      = false -> null
      - command                                     = [
          - "nginx",
          - "-g",
          - "daemon off;",
        ] -> null
      - container_read_refresh_timeout_milliseconds = 15000 -> null
      - cpu_shares                                  = 0 -> null
      - dns                                         = [] -> null
      - dns_opts                                    = [] -> null
      - dns_search                                  = [] -> null
      - entrypoint                                  = [
          - "/docker-entrypoint.sh",
        ] -> null
      - env                                         = [] -> null
      - group_add                                   = [] -> null
      - hostname                                    = "0531c9d02a21" -> null
      - id                                          = "0531c9d02a2131b73505a49bb162dd5ac887bc33a4be9c3d8beffa1afa56bd83" -> null
      - image                                       = "nginx:latest" -> null
      - init                                        = false -> null
      - ipc_mode                                    = "private" -> null
      - log_driver                                  = "json-file" -> null
      - log_opts                                    = {} -> null
      - logs                                        = false -> null
      - max_retry_count                             = 0 -> null
      - memory                                      = 0 -> null
      - memory_swap                                 = 0 -> null
      - must_run                                    = true -> null
      - name                                        = "training" -> null
      - network_data                                = [
          - {
              - gateway                   = "172.17.0.1"
              - global_ipv6_prefix_length = 0
              - ip_address                = "172.17.0.2"
              - ip_prefix_length          = 16
              - mac_address               = "82:c5:39:7b:7f:e8"
              - network_name              = "bridge"
                # (2 unchanged attributes hidden)
            },
        ] -> null
      - network_mode                                = "bridge" -> null
      - privileged                                  = false -> null
      - publish_all_ports                           = false -> null
      - read_only                                   = false -> null
      - remove_volumes                              = true -> null
      - restart                                     = "no" -> null
      - rm                                          = false -> null
      - runtime                                     = "runc" -> null
      - security_opts                               = [] -> null
      - shm_size                                    = 64 -> null
      - start                                       = true -> null
      - stdin_open                                  = false -> null
      - stop_signal                                 = "SIGQUIT" -> null
      - stop_timeout                                = 1 -> null
      - storage_opts                                = {} -> null
      - sysctls                                     = {} -> null
      - tmpfs                                       = {} -> null
      - tty                                         = false -> null
      - wait                                        = false -> null
      - wait_timeout                                = 60 -> null
        # (7 unchanged attributes hidden)

      - ports {
          - external = 80 -> null
          - internal = 80 -> null
          - ip       = "0.0.0.0" -> null
          - protocol = "tcp" -> null
        }
    }

  # docker_image.nginx will be destroyed
  - resource "docker_image" "nginx" {
      - id          = "sha256:f547e3d0d5d02f7009737b284abc87d808e4252b42dceea361811e9fc606287fnginx:latest" -> null
      - image_id    = "sha256:f547e3d0d5d02f7009737b284abc87d808e4252b42dceea361811e9fc606287f" -> null
      - name        = "nginx:latest" -> null
      - repo_digest = "nginx@sha256:f547e3d0d5d02f7009737b284abc87d808e4252b42dceea361811e9fc606287f" -> null
    }

Plan: 0 to add, 0 to change, 2 to destroy.
docker_container.nginx: Destroying... [id=0531c9d02a2131b73505a49bb162dd5ac887bc33a4be9c3d8beffa1afa56bd83]
docker_container.nginx: Destruction complete after 0s
docker_image.nginx: Destroying... [id=sha256:f547e3d0d5d02f7009737b284abc87d808e4252b42dceea361811e9fc606287fnginx:latest]
docker_image.nginx: Destruction complete after 0s

Destroy complete! Resources: 2 destroyed.
```

## Next Steps

In this guide, you installed Terraform, initialized a working directory, provisioned Docker resources, and destroyed them. These are the foundations of infrastructure as code, giving you the ability to version, share, and safely manage infrastructure changes.

To learn more:
- Dive into the [Terraform configuration language](https://developer.hashicorp.com/terraform/tutorials/configuration-language)
- Explore [Terraform providers](https://registry.terraform.io/browse/providers) for other platforms
