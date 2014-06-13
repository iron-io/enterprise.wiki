## Installation

### 1. Unpack the provided archive

```
unzip ironmq-x.y.z....zip
```

You will end up with a directory called `ironmq`, cd into that directory to
continue. 

### 2. Run install script:

```
./iron install
```

### 3. Start Services

This allows you to try it out:

```
./iron start
```

IronMQ will be running at http://localhost:8080 by default.

Keep that running while you do the next steps.

### 4. Create a new user and project

Keep the services running, then **in a new terminal window**, run the following commands
to create a new user and a new project.  

```
./iron -t superToken123 create user somebody@somewhere.com password
```

Grab the token that's printed after previous command, you'll need it for the
next ones.

```
./iron -t NEWTOKEN create project myproject
```

Then you can use that new project with the new token to use the API.


### 5. Change configuration

You may want to update the IronMQ port to 80 for instance or change
data directory.

- edit ironauth/config.json and/or ironmq/config.json

Note: be sure super_user.token from ironauth config matches super_token in ironmq config.

Also note: For this pre-release version of v3, IronMQ and IronAuth will both default to sending logs to Iron.io's internal tools in order to improve our product. We would appreciate keeping this turned on, however, it can easily be turned off from the config file by removing "stathat" and setting "logging":"to" to "stdout/stderr". Rest assured we are only collecting metadata and anything that might go wrong (it happens!). Thanks!

### 6. Ready for production? Setup upstart

```
sudo ./iron upstart
```

To restart with upstart:

```
sudo restart ironmq
sudo restart ironauth
```

See [[Upgrading|Upgrading]] for instructions on how to upgrade to a newer version.