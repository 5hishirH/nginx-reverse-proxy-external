# NGINX API Gateway

This project provides a simple and flexible API gateway using NGINX and Docker.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

### Installing

1.  Clone the repository:

    ```bash
    git clone https://github.com/your-username/your-repository.git
    ```

2.  Create a `.env` file in the root of the project and add the following environment variables:

    ```
    USER_SERVICE_HOST=your_user_service_host
    ORDER_SERVICE_HOST=your_order_service_host
    ```

3.  Build and run the container:

    ```bash
    docker-compose up -d
    ```

## Usage

The API gateway will be available at `http://localhost:8080`.

*   Requests to `/api/v1/auth/` will be forwarded to the user service.
*   Requests to `/api/v1/order/` will be forwarded to the order service.

## Automated Builds

This project uses GitHub Actions to automatically build and push the Docker image to the GitHub Container Registry (ghcr.io).

*   **Trigger**: A new image is built and pushed every time code is pushed to the `main` branch.
*   **Image Name**: `ghcr.io/<your-github-username>/<your-repo-name>`
*   **Tags**: The image is tagged with `latest` and the commit SHA.

You can pull the latest image using the following command:

```bash
docker pull ghcr.io/<your-github-username>/<your-repo-name>:latest
```
