Assumptions:
- AWS for IaaS
- RDS for DB

You will need to follow 4 steps:

1. Create the stack
1. Deploy MicroBosh
1. Deploy Bosh
1. Deploy CloudFoundry

### 1 - Creating the stack

1. Create a "Key Pair" called "bosh"
1. Create a Stack in Cloudformation with the `cloudformation.json` template
1. Wait, RDS takes a while to spin up

### 2 - Deploying MicroBosh
(from http://bosh.io/docs/deploy-microbosh-to-aws.html)

1. SSH to the Jumpbox
1. Install Bosh CLI:

 ```
 gem install bosh_cli bosh_cli_plugin_micro --no-ri --no-rdoc
 sudo apt-get install build-essential ruby ruby-dev libxml2-dev libsqlite3-dev libxslt1-dev libpq-dev libmysqlclient-dev
 ```

1. Create `workspace`, `workspace/deployments` and `workspace/releases` folders 
1. Clone this repo in `workspace/deployments`
1. Install [Spiff](https://github.com/cloudfoundry-incubator/spiff/releases/download/v1.0.3/spiff_linux_amd64.zip)
1. `cp secrets.example.yml secrets.yml` and fill in the secrets.yml variables
1. Run `./generate.sh`; If there are no errors you should have a `manifest.yml` file.
1. Copy `bosh.pem` to the `microbosh` folder
1. Find the latest stemcell by running `bosh public stemcells | grep light-bosh | grep xen-ubuntu-trusty-go_agent`
1. Download the stemcell by running `bosh download public stemcell light-bosh-stemcell-2847-aws-xen-ubuntu-trusty-go_agent.tgz`
1. Set the deployment by running: `bosh micro deployment ./manifest.yml`
1. Deploy microbosh: `bosh micro deploy ./light-bosh-stemcell-2847-aws-xen-ubuntu-trusty-go_agent.tgz`


### 3 - Deploying Bosh

1. Install Postgres CLI: `sudo apt-get install postgresql-client-common postegres-client`
1. Connect to Postgres: `psql -h RDS_HOST -U cfdb ccdb`
1. Create Databases and add extensions:

 ```
 CREATE DATABASE uaadb;
 CREATE DATABASE bosh;
 
 CREATE EXTENSION IF NOT EXISTS citext;
 \connect uaadb;
 CREATE EXTENSION IF NOT EXISTS citext;
 \connect bosh;
 CREATE EXTENSION IF NOT EXISTS citext;
 ```

1. Target microbosh: `bosh target 10.10.1.6` (default username and pass: admin/admin)
1. Find latest Regular and HVM Ubuntu light stemcells as well as the latest release from: http://bosh_artifacts.cfapps.io/

1. Upload stemcells:

 ```
 bosh upload stemcell https://s3.amazonaws.com/bosh-jenkins-artifacts/bosh-stemcell/aws/light-bosh-stemcell-2847-aws-xen-ubuntu-trusty-go_agent.tgz
 bosh upload stemcell https://s3.amazonaws.com/bosh-jenkins-artifacts/bosh-stemcell/aws/light-bosh-stemcell-2847-aws-xen-hvm-ubuntu-trusty-go_agent.tgz
 ```

1. Upload release:

 ```
 bosh upload release https://s3.amazonaws.com/bosh-jenkins-artifacts/release/bosh-2847.tgz
 ```

1. Go to the `bosh` folder of this repo and fill in the secrets: `cp secrets.example.yml secrets.yml`
1. Generate the manifest: `./generate.sh`
1. Set the manifest in bosh: `bosh deployment ./manifest.yml`
1. Deploy bosh: `bosh deploy`


## 4- Deploy Cloud Foundry
1. Connect to bosh: `bosh target 10.10.1.7` (username and password: admin/admin)
1. Find latest Regular and HVM Ubuntu light stemcells from: http://bosh_artifacts.cfapps.io/

1. Upload stemcells:

 ```
 bosh upload stemcell https://s3.amazonaws.com/bosh-jenkins-artifacts/bosh-stemcell/aws/light-bosh-stemcell-2847-aws-xen-ubuntu-trusty-go_agent.tgz
 bosh upload stemcell https://s3.amazonaws.com/bosh-jenkins-artifacts/bosh-stemcell/aws/light-bosh-stemcell-2847-aws-xen-hvm-ubuntu-trusty-go_agent.tgz
 ```
1. Clone Cloud Foundry release from https://github.com/cloudfoundry/cf-release
1. Upload release from `cf-release` folder: `bosh upload release releases/cf-200.yml` (use latest or desired version)
1. Go to the `manifests-small` folder of this repo and fill in the secrets: `cp secrets.example.yml secrets.yml`
1. Run `./generate_deployment_manifest > manifest.yml`
1. Set deployment target: `bosh deployment ./manifest.yml`
1. Deploy Cloud Foundry: `bosh deploy`
