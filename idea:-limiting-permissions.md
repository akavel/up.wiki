Numerous people suggested interesting ideas how maybe permissions could be dropped when running in "unsafe" mode, i.e. when the subprocess is re-spawned with every key which modifies the edited command. What follows is the list of approaches which might work to implement this idea, in random order, with annotations:

 - ❌ ~~run subprocess as "nobody" user~~ → this can access other programs running as nobody; also to do this, *increased* permissions are required (i.e. root) — I don't want to go this way
    - https://unix.stackexchange.com/questions/186568/what-is-nobody-user-and-group#186581
    - ["drop user permissions"](https://news.ycombinator.com/item?id=18295218) — the same IIUC
 - ❌ ~~`man capabilities`~~ → Linux is able to _grant_ some (partial) _root_ permissions, not to _drop_ some _regular user_ permissions (like writing files). An unprivileged user doesn't have any capabilities that we could drop.
 - ❔ "namespaces" → see containers
 - ❌ ~~"unshare [syscall?]"~~ →  it's apparently [possible](https://nullprogram.com/blog/2018/06/23/), but I believe it would only affect the top-level `bash`, not all the child processes in the actual pipeline... :/
 - ❔ [firejail](https://firejail.wordpress.com/features-3/man-firejail/)
 - ❔ overlayFS
 - ❔ limiting syscalls (["whitelist/blacklisting sys_unlink"](https://github.com/akavel/up/issues/13#issuecomment-432905237)) → see seccomp
 - ❌ ~~"start subprocess in a container" ([via](https://github.com/akavel/up/issues/13#issuecomment-432998259))~~ → for now it seems much too complicated and heavyweight for me for up; up is a small program, I don't see this as a good fit. Also, containers actually are not exactly advised for security. Anyway, see above "namespaces" and "overlayFS", etc. Also, you need to be root to setup a container/namespace.
 - ❌ ~~LD_PRELOAD~~ → IIUC, this wouldn't trap programs which don't use libc, e.g. any Go program
 - ❔ "seccomp" ([via](https://github.com/akavel/up/issues/8#issuecomment-432869536)) → This is usually used for sandboxing to whitelist syscalls, but can be used to reject certain syscalls or reject a syscall if certain flags are set. This could be used to setup a sandbox that rejects all syscalls that modify the filesystem. Note that this is not intercepting syscalls with ptrace but rather loading a filter into the kernel. This doesn't require root privileges like many of the other solutions.

## Discussion, Counterarguments


> Not all dangerous or undesirable actions necessarily involve modifying the file system -- and I might very well _want_ to execute a command that modifies the file system. ([via](https://github.com/akavel/up/issues/8#issuecomment-432764152))
