## Password authentication disabled from GitHub

If you run `git clone https://github.com/user/repo` and github tells you that "Support for password authentication was removed" then try using ssh authentication instead, https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account with a command like `git clone git@github.com:user/repo`