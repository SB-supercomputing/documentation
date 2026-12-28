# Good Conduct

> [!NOTE]
> **Cluster details.** <mark>Highlighted</mark> values are placeholders. Kitsune's queue names, module versions, paths, and addresses go in when the cluster is deployed.

Kitsune is shared by research groups from across the university and beyond, and the way one person uses it changes how it runs for everyone else. A runaway process on a login node or a job hammering the file system can slow down hundreds of other users. Everyone with a Kitsune account is expected to follow the practices on this page.

## 1. Keep work off the login nodes {#login-nodes}

When you connect to Kitsune you land on a login node. Many people are logged in to the same few login nodes at once, so they are meant for light tasks only:

- editing files and scripts
- compiling code
- moving, copying, and organizing files
- small file transfers
- submitting jobs and checking on them

Anything that does real computing belongs on the compute nodes. That includes batch jobs, your research programs, and any debugging or development that runs your code. Reach the compute nodes by [submitting a batch job](running-jobs.md) or by starting an interactive session with <mark>Kitsune interactive-session command</mark>.

> [!IMPORTANT]
> Don't run computations or other heavy processes on the login nodes. If your processes slow the system down for others, <mark>Kitsune enforcement policy</mark>.

> [!TIP]
> Each process on a login node is limited to <mark>login node memory limit</mark> of memory. Compute nodes have no such cap beyond the memory of the node itself.

### AI tools and agents {#ai}

AI coding assistants and agents can start many processes without you noticing. On Kitsune:

- Run AI tools and agents on compute nodes only, never on a login node.
- You are responsible for every process that runs under your account, including the ones an AI tool starts for you.
- Time used by an AI workload is charged to your allocation like any other job.

To use one, start an interactive session first, then point the tool at the compute node that session gives you.

### VS Code and other remote editors {#vscode}

VS Code's remote connection starts a server process on the machine it connects to, and that server can use a lot of memory and processor time. Connect it to a compute node inside an interactive session rather than to a login node. The same goes for similar editors such as Cursor.

### Examples for the login nodes {#login-examples}

- **Don't run research applications on a login node.** MATLAB, R, and Python scripts that crunch numbers or read large files all count. Use an interactive session instead.
- **Don't start lots of processes at once.** Compiling your code is fine, but a parallel build such as `make -j 32` takes over cores other people are using. Keep builds to a few parallel tasks, and don't run many transfers at the same time.
- **Don't poll too often.** A script that checks on your jobs should wait a few minutes between checks, not run several times a second.

## 2. Go easy on the shared file systems {#file-systems}

Kitsune's file systems are shared by every user on every node. Each one is built for a different kind of use, and following those uses keeps them responsive.

| File system | What to keep there | What to do there |
| --- | --- | --- |
| <mark>home path</mark> | scripts, settings files, and small source trees | edit and compile |
| <mark>project path</mark> | installed software, job scripts, and data you can't recreate | stage data in and out of jobs |
| <mark>scratch path</mark> | job input and output, and anything temporary | run your jobs |

> [!IMPORTANT]
> Run your jobs from scratch. Copy the inputs a job needs into scratch, have the job write its output there, and copy the results you want to keep to project space after the job ends.

A job should touch project space only to copy data in at the start and results out at the end. Keep the master copies of important files in home or project space, where you can recreate a run from them later.

### Scratch purge policy {#purge}

> [!CAUTION]
> Scratch is temporary. Files that haven't been accessed in <mark>Kitsune purge window</mark> may be deleted without notice. Touching files or changing their access times to keep them from being purged is not allowed: <mark>enforcement</mark>.

Copy anything you need to keep out of scratch as soon as the job that made it has finished. To see when files were last accessed, run `ls -lu`.

### More file system tips {#fs-tips}

- **Don't run jobs from your home directory.** Home is for your own files, not for job input and output.
- **Keep an eye on your quotas.** A job that keeps failing to write to a full file system puts load on it for everyone. When home fills up, jobs and even logins can fail, because programs keep small settings and cache files there.
- **Don't put huge numbers of files in one directory.** A few hundred is fine. Tens of thousands will slow down every command that reads the directory, for you and others. Split them into subdirectories.

## 3. Keep I/O light {#io}

Even on the right file system, a job that reads and writes constantly can slow things down for others.

- **Open each file once.** Opening and closing files inside a tight loop sends a request to the file system's metadata service every time, and that service is shared by all users. Open the files your program needs at the start and close them at the end.
- **Spread out heavy I/O.** Don't submit dozens of I/O-heavy jobs at once, and don't write checkpoint files more often than you need.
- **Write one restart file.** Instead of a file per process, use a parallel I/O library such as HDF5 or NetCDF to write a single file from the whole job.

> [!IMPORTANT]
> If your work needs heavy I/O, email [sbsc-help@stonybrook.edu](mailto:sbsc-help@stonybrook.edu) before you run it at scale. We can help you set it up so it runs well without slowing down other users.

## 4. Move data considerately {#transfers}

Large transfers use network capacity that the whole system shares.

- **Run only a few transfers at once.** Two or three `scp` or `rsync` sessions at a time are fine; twenty are not.
- **Bundle small files first.** Transferring thousands of small files one by one is slow and hard on the file system. Pack them into a single archive with `tar` and send that instead.

[Managing Your Files](managing-your-files.md) covers the transfer tools Kitsune supports.

## 5. Submit jobs that fit {#jobs}

- **Ask for what you need.** Request only the nodes and time your job will use. A small, short request usually starts much sooner than a large, long one.
- **Test before you scale up.** Try a new job script with a few minutes of run time on one node, using a quick test program, before you submit the full run.
- **Stay within memory.** A job that runs out of memory fails and can leave its nodes unusable for a while. Check how much memory your program uses with <mark>Kitsune job-monitoring tool</mark>.

[Running Jobs](running-jobs.md) and [Job Scripts](job-scripts.md) explain how to request resources. If you're not sure what your job needs, the [Help Desk](help-desk.md) page says how to reach us.
