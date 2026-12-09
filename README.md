# terraforms
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 4.2.0"
    }
  }
}

provider "docker" {
  host = "npipe:////./pipe/docker_engine"
}

# Step 1: Download the nginx image
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

# Step 2: Create the nginx container
resource "docker_container" "webserver" {
  name  = "terraform-nginx"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8000
  }
}
