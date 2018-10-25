Numerous people suggested interesting ideas how maybe permissions could be dropped when running in "unsafe" mode, i.e. when the subprocess is re-spawned with every key which modifies the edited command. What follows is the list of approaches which might work to implement this idea, in random order, with annotations:

 - run subprocess as "nobody" user [[1]](https://unix.stackexchange.com/questions/186568/what-is-nobody-user-and-group#186581)
 - `man capabilities`
 - firejail
 - overlayFS
 - limiting syscalls (["whitelist/blacklisting sys_unlink"](https://github.com/akavel/up/issues/13#issuecomment-432905237))
 - ["start up/subprocess in a container"](https://github.com/akavel/up/issues/13#issuecomment-432998259)