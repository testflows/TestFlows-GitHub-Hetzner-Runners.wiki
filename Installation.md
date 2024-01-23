``` {.bash}
pip3 install testflows.github.hetzner.runners
```

Check that the **github-hetzner-runners** utility was installed
correctly by executing the **github-hetzner-runners -v** command.

``` {.bash}
github-hetzner-runners -v
```

The **github-hetzner-runners** utility is installed in the
*\~/.local/bin/* folder. Please make sure that this folder is part of
the **PATH**.

``` {.bash}
which github-hetzner-runners
```

    ~/.local/bin/github-hetzner-runners

If your **PATH** is missing this folder on Ubuntu, modify your
*\~/.profile* and add the following section:

\~/.profile

:   ``` {.bash}
    # set PATH so it includes the user's private bin if it exists
    if [ -d "$HOME/.local/bin" ] ; then
        PATH="$HOME/.local/bin:$PATH"
    fi
    ```