This page explains how to set up a local Nightscout Server. 

# Table of content
* [Prerequisites](#prerequisites)
  * [MongoDB Access Control](#setting-up-mongodb-access-control)
* [Installation](#installation)
* [Development Tools](#useful-development-tools)

# Prerequisites
The OpenDiabetes UAM-Heuristik project was tested on Windows 10 and Linux (Debian 9, but other distributions should work as well)

The following external software needs to be installed on your system:
* Node.JS (latest vesion 10 LTS)
  * [Download Node.JS](https://nodejs.org/en/download/)
* A running MongoDB Server (version 3.x or newer)
  * [Installation tutorials](https://docs.mongodb.com/manual/installation/#tutorials)
* Git
  * [Download](https://git-scm.com/downloads)

## Setting up MongoDB Access Control
You may want to enable MongoDB access control. [This tutorial](https://docs.mongodb.com/manual/tutorial/enable-authentication) covers the topic extensively.

# Installation
The following commands can be executed in the linux bash shell as well as on windows with the Git CMD shell or an equivalent.

1. Clone the Nightscout cgm-remote-monitor repository
   * Switch to the `uam` branch
   * You may need to update with the original nightscout repository (`dev` branch)
<!-- -->
    git clone https://github.com/TUDa-BP-11/cgm-remote-monitor && cd cgm-remote-monitor
    git checkout -b uam
    git pull origin uam
    # update with original repository if necessary
    git remote add nightscout https://github.com/nightscout/cgm-remote-monitor.git
    git pull nightscout dev
    
2. Install required packages with npm
<!-- -->
    npm i

3. Set needed environment variables
   * How you do this depends on your system, but the names and contents stay the same

| Variable | Value | Explanation |
|----------|-------|-------------|
| `MONGO` | `mongodb://user:password@host:port/database` | Fully qualified URI for your MongoDB connection |
| `HOSTNAME` | `localhost` | Hostname to bind to |
| `PORT` | `8000` | Port of the server |
| `API_SECRET` | your api secret | API secret used for authentication |
| `ENABLE` | `careportal iob cob openaps pump bwg rawbg basal uam` | Enabled plugins |
| `INSECURE_USE_HTTP` | `true` | Use this if you don't use HTTPS (don't use this in production) |
| `NODE_ENV` | `development` | Only needed for development, disables caching of static files |

4. Start the server
<!-- -->
    npm run start

# Useful development tools
The following tools are recommend for debugging and development:
* [MongoDB Compass](https://www.mongodb.com/download-center/compass) for inspecting the Nightscout data
* [Postman](https://www.getpostman.com/downloads) for sending requests to the REST API
