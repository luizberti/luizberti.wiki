## Kernel
### Sources
- [`mainline`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git)
- [`linux-next`](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git)
- [`linux-stable`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git)
- [`linux-firmware`](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git)


## `sysconf`
### Network
- [Always set `TCP_NODELAY`](https://brooker.co.za/blog/2024/05/09/nagle.html)
- [`SO_LINGER`](https://blog.netherlabs.nl/articles/2009/01/18/the-ultimate-so_linger-page-or-why-is-my-tcp-not-reliable)


## `systemd`
### Sources
- https://github.com/systemd/systemd
- https://github.com/systemd/systemd-stable


## Misc
- https://git.kernel.org/pub/scm/libs/klibc/klibc.git
- earlyoom + zram (especially when we disable swap which we pretty much ALWAYS want to do)
- vm.overcommit + a bunch of other ideas (this comment is cool https://news.ycombinator.com/item?id=45662841)