# AnsibleLaptop Recipes and Patterns

Welcome to the AnsibleLaptop wiki!

Here you can find some common tasks, recipes and best practices.

## Backing up your configuration

If you have been rigorous about *always* using this process to make modifications to your setup,
you can simply backup the `~/.ansible_laptop/` directory to save your configuration.

Combine that with an offsite backup process for `/home`, and you can easily restore your developer
laptop.

## Adding third party RPMs by URL

The `my_packages` variable in `~/.ansible_laptop/setup.yml` has the following structure:

    # Add packages to the list below
    my_packages:
      names:
        - sshfs
        - screen
    #  urls:
    #    - http://download.cdn.viber.com/desktop/Linux/viber.rpm
    #    - https://github.com/atom/atom/releases/download/v1.8.0/atom.x86_64.rpm

You can add other URLs to the list, then run `make` and once the installation completes, I recommend
you comment out the `urls` part of the hash. If you do not comment out the `urls` portion, every
time you run `ansible-playbook`, Ansible has to download the file and attempt to install it. This will
slow down your playbook runs and is unnecessary in most cases.

## Adding aliases to ~/.bashrc

In your `~/.ansible_laptop/local.yml`, do something like this:

    ---
    - name: Local Tasks
      hosts: laptop
      become: true
      tasks:
        # bashrc modifications
        - name: Bash aliases
          lineinfile: dest=/home/kayvan/.bashrc line='{{ item | trim }}'
          become: false
          with_items:
            - alias ansibleLaptop='pushd ~/AnsibleLaptop; make; popd'
            - alias sshMyHost='ssh -p 6789 myuser@internalhost'

Running `make` will then append the aliases to your `.bashrc`.

## Google Authenticator and two-factor authentication for SSH

This recipe is based on http://www.cyberciti.biz/open-source/howto-protect-linux-ssh-login-with-google-authenticator/

- In your `~/.ansible_laptop/setup.yml`, add `google-authenticator` to your `my_packages.names` like this:

        # Add packages to the list below
        my_packages:
          names:
            - sshfs
            - screen
            - google-authenticator
        #  urls:
        #    - http://download.cdn.viber.com/desktop/Linux/viber.rpm
        #    - https://github.com/atom/atom/releases/download/v1.8.0/atom.x86_64.rpm

- In your `~/.ansible_laptop/local.yml`, put this snippet:

        # Tweaks for sshd
        - name: Set up ssh for google-authenticator
          lineinfile:
            dest: /etc/ssh/sshd_config
            regexp: '^ChallengeResponseAuthentication no'
            line: 'ChallengeResponseAuthentication yes'
            backrefs: yes
          register: sshd_tfa
        - name: pam.d fix for google-authenticator
          lineinfile:
            dest: /etc/pam.d/sshd
            line: 'auth optional pam_google_authenticator.so'
          register: sshd_tfa_pam
        - name: restart SSHD
          service: name=sshd state=restarted
          when: sshd_tfa.changed or sshd_tfa_pam.changed

- Run `make` to apply these changes and restart `sshd`

- Run `google-authenticator` as the user(s) for whom you want to use two-factor-auth.
