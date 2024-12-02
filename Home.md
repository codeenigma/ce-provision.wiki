Welcome to the ce-provision wiki!

# What is ce-provision?
Standing on the shoulders of the open source automation tool, [Ansible](https://www.ansible.com/), ce-provision makes it easy and fast to roll out infrastructure and centrally manage software on Linux servers. [Give me the technical details.](technical)

# What do I need?
To get started with ce-provision you need a computer capable of running [bash](https://www.gnu.org/software/bash/) and [Ansible](https://www.ansible.com/). It's easier if you use Debian Linux, because we have automated installation scripts for you, but it's not obligatory for the controller to run Debian. [Help me to get started.](getting-started)

# Why does this exist?
We are a web development and support agency, with a large part of our business coming from help organisations manage their web hosting. We prefer a "shared responsibility model", which means we like to co-manage infrastructure with the people we work with.

Using [Ansible](https://www.ansible.com/) as we do to capture server configuration in code allows us to let other people play with server configuration in real time, we can then capture their changes later. This is in stark contrast to more traditional configuration management tools such as Puppet, where any change is almost immediately undone.

Ansible is also "stateless", which is preferable under our model for managing cloud infrastructure. Products like Terraform are designed to remember the state of an account and rigidly control the hardware, but if people make changes without using Terraform it can become hard to unpick. As with the server configuration part of ce-provision, taking this approach allows our partners to make changes to their cloud accounts without fear of breaking their setup, and we can fold those changes in later.

It just makes working together so much easier.

## Why Ansible?
Finally, Ansible is such a versatile tool we can use it across the board, from infrastructure provisioning, to configuration management, to code deployments and beyond. This has the huge advantage of being able to learn one product and language to do all your DevOps and SysOps. This is why the Code Enigma tools are centred on Ansible.