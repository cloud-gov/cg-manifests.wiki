Assumptions:
- AWS for IaaS
- RDS for DB

### Deploying Cloud Foundry with this Repo:

1. Create a "Key Pair" called "bosh".
1. Create a Stack in Cloudformation with the `cloudformation.json` template. 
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