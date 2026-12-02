# MicroServicesDeployment


![GHCR packages](images/packages.png)


![Running containers](images/containers.png)


![Order to Catalog request](images/feign-request.png)

**Why does the workflow run Maven before building the Docker image?**
Docker only copies the jar into the image, it doesn't compile anything. So Maven needs to run first to make the jar.

**Why can the deployment repository run the application without source code?**
The images are already built and pushed to GHCR by GitHub Actions. The compose file just pulls them and runs them, so the code isn't needed.

**Why does Order use catalog rather than localhost?**
In a container, localhost is the container, not Catalog. Compose lets the services find each other by name, so Order uses catalog to reach it.

*Added `SPRING_H2_CONSOLE_SETTINGS_WEB_ALLOW_OTHERS: "true"` to `compose-deploy.yam` for local testing.
