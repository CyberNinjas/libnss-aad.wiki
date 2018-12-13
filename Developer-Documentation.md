**Note: this documentation is for maintainers, and is updated frequently; for official documentation please consult the `libnss-aad` [README](https://github.com/outlook/libnss-aad/blob/master/README.md#libnss-aad-linux-name-switch-service-plugin-for-passwd-and-group-lookups-into-azure-active-directory).**

## Tools

- [getent](https://linux.die.net/man/1/getent)

Example:

```terminal

    gentent passwd $(whoami)

```

- [strace](https://strace.io)

Example:

```terminal

    sudo strace nscd -d 2>&1

    sudo strace nscd -d 2>&1 | grep nss_aad

    strace -ttt getent passwd $(whoami)

```

## Resources

- [Name Service Switch (The GNU C Library)](https://www.gnu.org/software/libc/manual/html_node/Name-Service-Switch.html)