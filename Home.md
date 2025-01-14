Welcome to the ce-provision wiki! To find out more about Code Enigma and our other tools, see [our main GitHub page](https://github.com/codeenigma).

# What is ce-provision?
Standing on the shoulders of the open source automation tool, [Ansible](https://www.ansible.com/), ce-provision makes it easy and fast to roll out infrastructure and centrally manage software on Linux servers. [Give me the technical details.](technical)

# What do I need?
To get started with ce-provision you need a computer capable of running [bash](https://www.gnu.org/software/bash/) and [Ansible](https://www.ansible.com/) to be your "controller". It's easier if you use [Debian Linux](https://www.debian.org/distrib/), because we have automated installation scripts for you, but it's not obligatory for the controller to run Debian. On your personal computer you will need to have [the Git version control system installed](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

[Help me to get started.](installation)

# Why does this exist?
The main reason we created these tools with Ansible is because it is such a versatile tool that we can use it across the board, from infrastructure provisioning, to configuration management, to [code deployments](https://github.com/codeenigma/ce-deploy) and beyond. This has the huge advantage of being able to learn one product and language to do all your DevOps and SysOps. Our aim here is to provide a huge set of open source building bricks and some suggestions as to how to use them.

It goes further than that though. We are a web development and support agency, with a large part of our business coming from help organisations manage their web hosting. We prefer a "shared responsibility model", which means we like to co-manage infrastructure with the people we work with. Because of this, Ansible's nature holds certain advantages over other models, which might be preferred by people operating more rigidly controlled environments.

Using [Ansible](https://www.ansible.com/) as we do to capture server configuration in code allows us to let other people play with server configuration in real time, we can then capture their changes later. This is in stark contrast to more traditional configuration management tools (such as [Puppet](https://www.puppet.com/)), where any change is almost immediately undone unless the server agent is stopped.

Ansible is also "stateless", which is preferable under our model for managing cloud infrastructure. Products like [Terraform](https://www.terraform.io/), which we used to use extensively, are designed to remember the state of an account and rigidly control the hardware. But if people make changes without using Terraform it can become hard to unpick. As with the server configuration part of ce-provision, taking the Ansible approach - no state and no agents - allows our partners to make changes to their cloud accounts without fear of breaking their setup, and we can fold those changes in later.

It just makes working together so much easier.