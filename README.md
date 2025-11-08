# cloudsetup
This repository is build for my assessment which automates setup of cloud instracture and runs docker container to host a web page and integrates ci/cd pipeline for any changes to the webpage.
# Part 1 : Infrastructure Setup 

Use terraform to automate your EC2 server setup.

cd ../networking
terraform init
terraform plan
terraform apply

# Part 2 : Configuration Management 

Use ansible to automate server configuration to install docker

ansible-playbook -i inventory.ini deploy-container.yml

# Part 3 : Docker Container Deployment 

Use ansible to deploy docker container running a sample web application

cd ansible
ansible-playbook -i hosts.ini nginx-deploy.yml


# Part 4 : CI/CD Pipeline Integration

Integrate a github pipeline to psuh any changes to yur code

git add .
git commit -m "trigger pipeline"
git push origin main
