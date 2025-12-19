# Primary User

- Creates a new user with the designated username
    - If no username is specified, it will defalt to `operator`
    - The default credentials can be changed in the playbook
- Adds the user to sudoers
- Configures SSH, Vim, and Tmux. Config files for Vim and Tmux can be found in `./files`
