# Misc tips,commands and tools

# Misc tips,commands and tools

### gdb commands
set pagination off<br>
set target-async on<br>
set non-stop on

### testing using prt fwd
mkfifo /tmp/ajit<br>
nc -l local_port < /tmp/ajit | nc remote_host remote_port > /tmp/ajit

### Understand compilation
https://www.toptal.com/c-plus-plus/c-plus-plus-understanding-compilation

### C++11
https://blog.smartbear.com/development/the-biggest-changes-in-c11-and-why-you-should-care/

C++14
http://www.drdobbs.com/cpp/the-c14-standard-what-you-need-to-know/240169034?pgno=1

### C++17
https://www.bfilipek.com/2017/01/cpp17features.html

http://preshing.com/20131125/acquire-and-release-fences-dont-work-the-way-youd-expect/
http://preshing.com/20150402/you-can-do-any-kind-of-atomic-read-modify-write-operation/

http://www.martinbroadhurst.com/

### Books
https://wiki.hsr.ch/PeterSommerlad/files/ADCCPP2014_SimpleC++14.pdf
https://doc.lagout.org/programmation/C/Meyers.Effective.Modern.C++.en.pdf
https://herbsutter.com/gotw/

### tricks
x/i is invaluable as a quick way to disassemble memory:
(gdb) x/5i schedule
   0xffffffff8154804a <schedule>:   push   %rbp
   0xffffffff8154804b <schedule+1>: mov    $0x11ac0,%rdx
   0xffffffff81548052 <schedule+8>: mov    %gs:0xb588,%rax
   0xffffffff8154805b <schedule+17>:    mov    %rsp,%rbp
   0xffffffff8154805e <schedule+20>:    push   %r15
If I'm stopped at a segfault in unknown code, one of the first things I try is something like x/20i $ip-40, to get a look at what the code I'm stopped at looks like.
A quick-and-dirty but surprisingly effective way to debug memory leaks is to let the leak grow until it consumes most of a program's memory, and then attach gdb and just xrandom pieces of memory. Since the leaked data is using up most of memory, you'll usually hit it pretty quickly, and can try to interpret what it must have come from.

Pasted from <https://blogs.oracle.com/linux/8-gdb-tricks-you-should-know-v2> 
