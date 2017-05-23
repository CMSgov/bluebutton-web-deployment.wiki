# hhs_ansible

hhs_ansible is a repository of [Ansible](http://www.ansible.com) scripts that can be used to build and manage a Blue Button on FHIR API platform. The scripts build and configure a database server and application server in an Amazon Web Services (AWS) Virtual Private Cloud (VPC). This is a "companion" to the [hhs_oauth_server](https://github.com/HHSIDEAlab/hhs_oauth_server) repository.

hhs_ansible is a suite of scripts that:
* Create AWS EC2 server instances
* Deploy Software
* Configure the installation
* Manage the update and patching process
* Collect configuration data 

The objective is to enable the suite of scripts to build, deploy and manage the machines in an environment without requiring manual intervention. By changing a two variables files the same scripts can be used to create identically configured systems in different VPCs. eg. Development, Test and Production.

hhs_ansible uses the AWS Command Line toolkit to commission servers and integrate them with other AWS Services. eg. Simple Storage Service (S3), Application Load Balancers (ALB), Simple Email Service (SES) etc. As such it uses AWS Keys and Secrets to control access. 

Deploying his_ansible will require you to create "service accounts." It is highly recommended that you avoid configuring systems via hhs_ansible using your default account credentials. Instead use the AWS Identity Access Management (IAM) service to create service accounts. This will isolate the impact of any key/secret changes that are necessary.

## Documentation

* [[Configure hhs_ansible]]
* [[Create Servers]]
* Install Software
* Configure Application
* Manage Patches and Updates

## Copyright

hhs_ansible was created by Mark Scrimshire ([@ekivemark](http://ekivemark.com)). The repository is provided to the US Department of Health and Human Services (HHS), Centers for Medicare and Medicaid Services (CMS) as part of the Blue Button on FHIR API project ([BBAPI](http://go.cms.gov/bluebutton)). The hhs_ansible repository is also published via [TransparentHealth](http://TransparentHealth.org).