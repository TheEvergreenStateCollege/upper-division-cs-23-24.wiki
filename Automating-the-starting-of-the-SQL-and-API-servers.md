Certainly! Below is a formatted version of your instructions for a GitHub wiki page:

---

# Auto-Restart Docker PostgreSQL and API Server

## A. Auto-Restart Docker PostgreSQL:

If you run `docker ps` and don't see a running database, follow these steps:

```bash
docker run -e POSTGRES_PASSWORD=<changeMe> --name=<changeMe> --restart always -d -p 5432:5432 postgres:14
```

This command ensures a persistent database by restarting the Docker container always.

```bash
sudo docker exec -u postgres -it database1 psql
```
This connects connects an interactive terminal to give you a good check that it is running.

## B. Auto-Start Your API Server:

### Step 1: Write a Script

Write a script in a convenient location for your user scripts. Here is an example script (`api-server-start.sh`):

```bash
#!/bin/bash

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# Port for the web server
PORT=5000

# Check if the port is in use
if ! lsof -i :$PORT > /dev/null
then
  echo "Port $PORT is not in use. Starting the application..."
  cd /home/ubuntu/Workspace/upper-division-cs/web-24wi/projects/pswish/api-server
  /usr/local/bin/npm run dev
else
  echo "Port $PORT is already in use. Nothing to do. If this is a zombie process, run>>> . ~/port-checker.sh"
fi
```

### Step 2: Create a Symlink for npm

```bash
sudo ln -s /home/ubuntu/.nvm/versions/node/v20.11.0/bin/npm /usr/local/bin/npm
```

### Step 3: Set Up a Cron Job for Local Restart and Checking

Run `crontab -e` and insert these two lines at the bottom:

```bash
*/10 * * * * ~/api-server-start.sh
@reboot ~/api-server-start.sh
```

The first one runs every ten minutes to check if the server is running and starts it if not.
The second one runs a script right after a server reboot

### Step 3.1: Set Up a Cron Job for After a Sudo Reboot

Run `sudo crontab -e` and add the following line at the bottom:

```bash
@reboot ~/api-server-start.sh
```

### Step 4: Install the Mail App

```bash
sudo apt install mailutils
```

Run through the setup, pick a local installation to simplify configuration, and then run:

```bash
mail
```

...to view your messages.

### Step 5: Test Your Webpage

Make sure your registered domain name (blah...blah.arcology.builders) works and check that ports 5000 and 5432 are in LISTEN.

---

These steps provide a comprehensive guide to automatically restarting Docker PostgreSQL and an API server, along with additional details for monitoring and troubleshooting. 
Cron jobs are a critical piece of automation, they handle all sorts of tasks on the local level. I hope this helped get past any blockage. 

Finally for a live example: here is mine up and running: http://pswish-corp.arcology.builders:5000/ and http://pswish-corp.arcology.builders:5000/api/product