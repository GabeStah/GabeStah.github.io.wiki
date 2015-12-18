Check if the shell is expected (/bin/bash):

```echo $SHELL```

If necessary, change the path to the proper shell:

```chsh -s /bin/bash```

... or change shell of other user as `root`:

```chsh -s /bin/bash username```

To resolve the command prompt display, add this to `~/.bashrc`:

```export PS1='[\u@\h \w] '```

Save and relog.