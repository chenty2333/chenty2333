![West Lake, Hangzhou](west-lake.svg)

# Tianyi Chen · 陈天意

I’m an undergraduate at Hangzhou Normal University. I study operating systems by building one.

**[TheKernel](https://github.com/chenty2333/TheKernel)** is an x86-64 operating system I’m writing in Rust. It runs unmodified Linux programs, from [a BusyBox shell](https://github.com/chenty2333/TheKernel#boot-a-shell) to [a Weston desktop](https://github.com/chenty2333/TheKernel/blob/main/docs/graphics-rootfs.md#use-the-desktop).

For a short tour, [follow `pipe2` through the kernel](https://github.com/chenty2333/TheKernel/blob/main/docs/components.md#when-does-a-file-descriptor-become-visible). If the kernel reserves two file descriptors but can’t copy their numbers back to the caller, can another thread use them?

I work on **Linux** too. I fixed a case where [`epoll` could report success](https://github.com/torvalds/linux/commit/9f2b8f4a452db79741c06e6ea91448347f4a975c) without providing the wakeup protection the caller asked for. I’ve also written tests for [when `mmap` merges adjacent mappings](https://github.com/torvalds/linux/commit/c32fddc0a01da9627789cd5cb3add00b75081da6) and [which CPUs `sched_ext` can select](https://github.com/torvalds/linux/commit/46eb991947d45f7e3bf4fc9d9e3b1c3454627400).

On the tools side, I added [ring buffer support to `bpftool`](https://github.com/torvalds/linux/commit/b5dc1b184f32077f45c9d31514f166b6388fa57f) and fixed [`perf sched stats`](https://github.com/torvalds/linux/commit/9910ee15c9fc024e713b66403edf23976d33a857) so it won’t subtract one CPU’s counters from another’s. Lately I’ve been tracing how a lock holder can stall a service in another cgroup when it [runs out of CPU time](https://blog.tychen.cc/en/blogs/cpu-max) or [waits behind unrelated writes](https://blog.tychen.cc/en/blogs/io-max).

[Writing](https://blog.tychen.cc/en) · [中文博客](https://blog.tychen.cc/) · [Email](mailto:hi@tychen.cc)
