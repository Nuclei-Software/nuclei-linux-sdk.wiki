# Sample output for git clone

This is a sample output for clone repo using shallow clone with submodule.

~~~shell
$ git clone https://gitee.com/Nuclei-Software/nuclei-linux-sdk.git
Cloning into 'nuclei-linux-sdk'...
remote: Enumerating objects: 1057, done.
remote: Counting objects: 100% (154/154), done.
remote: Compressing objects: 100% (138/138), done.
remote: Total 1057 (delta 84), reused 0 (delta 0), pack-reused 903
Receiving objects: 100% (1057/1057), 303.82 KiB | 426.00 KiB/s, done.
Resolving deltas: 100% (654/654), done.
(base) hqfang@whss1 [11:13:55]:~/workspace/software/reference/nuclei-linux-sdk
$ git log -1
commit cb79da15e0c8ab40b3d36ad589d25f043db6fae2 (HEAD -> dev_nuclei_next, origin/dev_nuclei_next, origin/HEAD)
Author: Huaqi Fang <578567190@qq.com>
Date:   Wed Apr 13 14:16:53 2022 +0800

    build: change to support old version of mtools in ubuntu 18.04

    Signed-off-by: Huaqi Fang <578567190@qq.com>
(base) hqfang@whss1 [11:10:23]:~/workspace/software/reference
$ cd nuclei-linux-sdk/
(base) hqfang@whss1 [11:10:25]:~/workspace/software/reference/nuclei-linux-sdk
$ git submodule update --init --depth=1
Submodule 'buildroot' (https://gitee.com/Nuclei-Software/buildroot.git) registered for path 'buildroot'
Submodule 'freeloader' (https://gitee.com/Nuclei-Software/freeloader.git) registered for path 'freeloader'
Submodule 'linux' (https://gitee.com/Nuclei-Software/linux.git) registered for path 'linux'
Submodule 'opensbi' (https://gitee.com/Nuclei-Software/opensbi.git) registered for path 'opensbi'
Submodule 'u-boot' (https://gitee.com/Nuclei-Software/u-boot.git) registered for path 'u-boot'
Cloning into '/home/hqfang/workspace/software/reference/nuclei-linux-sdk/buildroot'...
Cloning into '/home/hqfang/workspace/software/reference/nuclei-linux-sdk/freeloader'...
Cloning into '/home/hqfang/workspace/software/reference/nuclei-linux-sdk/linux'...
Cloning into '/home/hqfang/workspace/software/reference/nuclei-linux-sdk/opensbi'...
Cloning into '/home/hqfang/workspace/software/reference/nuclei-linux-sdk/u-boot'...
remote: Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
remote: Enumerating objects: 4583, done.
remote: Counting objects: 100% (4583/4583), done.
remote: Compressing objects: 100% (2315/2315), done.
remote: Total 2409 (delta 1386), reused 932 (delta 81), pack-reused 0
Receiving objects: 100% (2409/2409), 451.67 KiB | 568.00 KiB/s, done.
Resolving deltas: 100% (1386/1386), completed with 1344 local objects.
From https://gitee.com/Nuclei-Software/buildroot
 * branch            2665fb0c19b94c1fe7ff980be772bcae7875fa68 -> FETCH_HEAD
Submodule path 'buildroot': checked out '2665fb0c19b94c1fe7ff980be772bcae7875fa68'
remote: Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
remote: Enumerating objects: 13, done.
remote: Counting objects: 100% (13/13), done.
remote: Compressing objects: 100% (7/7), done.
remote: Total 7 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (7/7), 5.31 KiB | 1.77 MiB/s, done.
From https://gitee.com/Nuclei-Software/freeloader
 * branch            6ea02b76e6700e08f32f82c728e3a4fe1768a570 -> FETCH_HEAD
Submodule path 'freeloader': checked out '6ea02b76e6700e08f32f82c728e3a4fe1768a570'
remote: Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
remote: Enumerating objects: 55440, done.
remote: Counting objects: 100% (55440/55440), done.
remote: Compressing objects: 100% (28753/28753), done.
remote: Total 29555 (delta 24639), reused 2080 (delta 601), pack-reused 0
Receiving objects: 100% (29555/29555), 15.44 MiB | 4.56 MiB/s, done.
Resolving deltas: 100% (24639/24639), completed with 23856 local objects.
From https://gitee.com/Nuclei-Software/linux
 * branch                67b5b7eb2560c28f94c67e820debdd4e111289ad -> FETCH_HEAD
Submodule path 'linux': checked out '67b5b7eb2560c28f94c67e820debdd4e111289ad'
remote: Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
remote: Enumerating objects: 48, done.
remote: Counting objects: 100% (48/48), done.
remote: Compressing objects: 100% (28/28), done.
remote: Total 29 (delta 15), reused 3 (delta 1), pack-reused 0
Unpacking objects: 100% (29/29), 6.48 KiB | 736.00 KiB/s, done.
From https://gitee.com/Nuclei-Software/opensbi
 * branch            57b8b850b6a00628985b7918a96ccb968e1a3c10 -> FETCH_HEAD
Submodule path 'opensbi': checked out '57b8b850b6a00628985b7918a96ccb968e1a3c10'
remote: Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
remote: Enumerating objects: 5192, done.
remote: Counting objects: 100% (5192/5192), done.
remote: Compressing objects: 100% (2545/2545), done.
remote: Total 2666 (delta 2430), reused 194 (delta 89), pack-reused 0
Receiving objects: 100% (2666/2666), 522.04 KiB | 652.00 KiB/s, done.
Resolving deltas: 100% (2430/2430), completed with 2316 local objects.
From https://gitee.com/Nuclei-Software/u-boot
 * branch              689711afb6fb2c77fe01d3d638f6ae42a7cd9994 -> FETCH_HEAD
Submodule path 'u-boot': checked out '689711afb6fb2c77fe01d3d638f6ae42a7cd9994'
(base) hqfang@whss1 [11:13:06]:~/workspace/software/reference/nuclei-linux-sdk
$ git status
On branch dev_nuclei_next
Your branch is up to date with 'origin/dev_nuclei_next'.

nothing to commit, working tree clean
(base) hqfang@whss1 [11:13:36]:~/workspace/software/reference/nuclei-linux-sdk
$ git submodule
 2665fb0c19b94c1fe7ff980be772bcae7875fa68 buildroot (2665fb0c)
 6ea02b76e6700e08f32f82c728e3a4fe1768a570 freeloader (6ea02b7)
 67b5b7eb2560c28f94c67e820debdd4e111289ad linux (67b5b7eb2)
 57b8b850b6a00628985b7918a96ccb968e1a3c10 opensbi (57b8b85)
 689711afb6fb2c77fe01d3d638f6ae42a7cd9994 u-boot (689711af)
$ cd ../
$ du -sh nuclei-linux-sdk/
1.7G    nuclei-linux-sdk/
~~~

