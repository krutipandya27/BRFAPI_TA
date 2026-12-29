# SETUP GUIDE | SQL SERVER USING DOCKER 


##  Install Docker Desktop


1. Open the official Docker website:

   https://www.docker.com/products/docker-desktop/

2. Click on **Download Docker Desktop**.
3. Select the appropriate version for your Mac:
   - Apple Silicon (M1/M2/M3/M4).
   - Intel Chip.

4. Open the downloaded `.dmg` file.
5. Drag Docker into the Applications folder.
6. Open Docker Desktop.
7. Complete the initial setup instructions.

###  Verify Docker Installation

Open the terminal and execute:

```bash
docker --version
```

This displays the installed Docker version.

Next, check whether Docker is running:

```bash
docker info
```

If Docker is running correctly, it will display information about the Docker installation.

---

## Download the SQL Server Docker Image

A Docker image is a template used to create a Docker container.

We will use Microsoft's official SQL Server 2022 image.

###  Open Terminal

Execute the following command:

```bash
docker pull mcr.microsoft.com/mssql/server:2022-latest
```

This downloads the SQL Server 2022 image.

###  Verify the Download

Execute:

```bash
docker images
```

You should see an image similar to:

```text
REPOSITORY                     TAG
mcr.microsoft.com/mssql/server  2022-latest
```

---

## Create and Run the SQL Server Container

Now we will create a Docker container using the downloaded SQL Server image.

###  Execute the Docker Run Command

```bash
docker run -e "ACCEPT_EULA=Y" \
-e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" \
-p 1433:1433 \
--name sqlserver \
--hostname sqlserver \
-v sqlserver_data:/var/opt/mssql \
-d mcr.microsoft.com/mssql/server:2022-latest
```



**Important:**

- Replace the sample password with your own strong password.
- Use at least eight characters, including uppercase letters, lowercase letters, numbers, and symbols.
- Do not share or commit your actual database password to GitHub.
- Keep Docker Desktop running.

### Check Whether the Container Is Running

```bash
docker ps
```

You should see your SQL Server container.

Example:

```text
CONTAINER ID   IMAGE
xxxxxxxx       mcr.microsoft.com/mssql/server:2022-latest

NAMES
sqlserver
```

### Check SQL Server Logs

Execute:

```bash
docker logs sqlserver
```

Wait until the logs display:

```text
SQL Server is now ready for client connections.
```

This indicates that SQL Server has started successfully.

---

## Install the SQL Server Extension in VS Code

Now we will install the extension required to connect SQL Server with Visual Studio Code.

###  Open VS Code

Open Visual Studio Code.

###  Open Extensions

1. Click on the Extensions icon in the left sidebar.
2. Search for:

   `SQL Server (mssql)`

3. Find the Microsoft-published **SQL Server (mssql)** extension.
4. Click **Install**.

###  Verify Installation

After installation, the MSSQL extension will be available in VS Code.

---

## Connect SQL Server with VS Code

Now we will establish a connection between VS Code and our Docker SQL Server container.

###  Open the Command Palette

Press:

```text
Command + Shift + P
```

Search for:

```text
MS SQL: Connect
```

Select the connection command.

### Enter Connection Details

VS Code will ask for the SQL Server connection information.

Enter the following details:

| Field | Value |
|---|---|
| Server Name | `localhost,1433` |
| Authentication Type | SQL Login |
| User Name | `sa` |
| Password | Your SA password |
| Database Name | `master` |
| Encrypt | Optional|
| Trust Server Certificate | True |

###  Connect

After entering all the details:

1. Click Connect.
2. Wait for VS Code to establish the connection.
3. Check the MSSQL connection interface.

If the connection succeeds, SQL Server is now connected to VS Code.

---
