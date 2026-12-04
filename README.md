# CIS345-Project-2


xv6 x86 was previously downloaded by accident as I thought that I had to use that for the first 3 assignments.

first thing I did was ensure I had not deleted any files making use of ls inside of xv6-public. upon seeing we do have the directories needed such as syscall.c and syscall.h and Makefile amongst others.

first thing I did was edit syscall.h by adding a define SYS_pgaccess 22 after which i saved and exited the directory.

next I'm editing syscall.c to include the system call handler, of pgaccess
did it by extern int sys_pgaccess(void);

next still in syscall.c I will connect call 22 to the handle name similarly to how getpid works

now after saving I will edit the user.h file to declare pgaccess() function, allowing user programs within xv6 x86 to recognize and call the new system call once it is implemented.

doing this by adding directly under int uptime under the system calls section.

I modified usys.S to add the SYSCALL(pgaccess) entry, allowing user programs to transition the code from user space to kernel by generating the necessary assembly code.

now that I have done some of the work needed before implementing pgaccess, I will now review the pages of walkpgdir, copyout within vm.c and page table flag definitions within mmu.h

after reviewing walkpgdir and copyout and doing research as to what the code does i have a better understanding of the code and what I may need to do as I implement the pgaccess function

now after reviewing mmu.h I was able to see that there was no flag defined for accessing the code, after some research, I was able to find out that there is one but it is not defined, so i defined it and gave it the 0x020 hexadecimal value.

now I will begin to implement the function pgaccess, by first editing and including it within sysproc.c

After declaring the function I created the variables needed for the function, such as int base, npages, and maskaddr.

base is in charge of acquiring/receiving the initial virtual address, npages counts the number of pages to scan, maskaddr saves the address of the output buffer.

next I made use of myproc() function to access the current process.

after adding the myprocs, i made use of argint() function and if statements to retrieve the three arguments passed by the user program. those beings the ones for my variables and what they do is as previously stated. if one or more of the arguments cannot be retrieved the system call will return -1.

if all three arguments are successfully retrieved, the function will pass them along the current process's page directory and memory size to pgaccess_scan function, which will be in charge of the page scanning logic

after the implementation of the system call handler in sysproc.c, I am now modifying defs.h to declare the pgaccess_scan() function, which will allow the system call handler to call the function to be implemented within vm.c

inside of vm.c I'm implementing pgaccess_scan() function, first I began by declaring the necessary varaibles to validate the memory addresses, examine the page-table entries, and give me the resulting unsigned bitmask.

after the declarations, i validated the arguments by ensuring that the number of pages remained between 1 and 32 inclusive, and that the starting address was page-aligned.

next I calculated the ending address to ensure the address calculation did not overflow and that the requested range was within the current process's memory size. If any of these conditions were not met then the function would return -1.

after validating the address range, I created a loop to go through every requested page. Within the loop, I made use of walkpgdir() function to locate the pagetable entries. then following the instructions given to me I checked to see if the entry existed and was user accessible, if any of those conditions failed to be met the function will return -1

next I validated the output buffer. Calculating its ending address to ensure that it did not overflow or exceed the current process's memory size. I also ensured that the output buffer did not overlap with the scanned memory region. and included a loop to verify that every page containing the output buffer was present, user accessible, and writeable. if any of those failed the function will return -1.

after validating the arguments, another loop was created to examine the accessed bit of each requested page. if the accessed bit was set, then i made use of bitwise operations to set the corresponding bit within the unsigned mask while preserving any previously set bits.

after generating the unsigned bitmask, I made use of the copyout() function to transfer the restul from kernel to user. After which a loop was made with the purpose of clearing the accessed bit of every scanned page, while preserving flags and adddresses. using lcr3(), i invalidated the cache translations, allowing future memory accesses to set the accessed bit again, if everything was successful then the function returns 0.

next is to create pgaccesstest.c to test the functionality of the new system call. including necessary headers and declared the varaibles needed to allocate the memory, perform memory accesses, and store the resulting bitmask.

After declaring the variables, I made use of sbrk() to allocate memory on the heap and PGROUNDUP() to ensure that the starting address was page-aligned.

after allocating and aligning the memory, I implemented the 6 required tests to verify the accuracy of the bitmask, and the other requirements.

After implementing the 6 required tests, I implemented the two workloads requested for the project. using nested loops to perform 16 writes per interval, with each workload having a total of 10 intervals. The intervals are different in that workload 1 alternates between pages 0 and 1, while the second one goes through all 16 pages.
After each interval I made use of pgaccess() function to find out the number of bits set within the mask and how many pages were accessed.

I then modified Makefile by adding my test _pgaccesstes under the UPROGS section, allowing me to run the program within xv6.

test 1: accessed pages 0, 3, and 7, returning 0x89
test 2: access no aditional pages so it returns 0x0
test 3: accessed page 3 again, returning 0x8
test 4: accessed page 31, returning 0x80000000
test 5: All four purposefully invalid arguments returned -1 as expected
test 6: the invalid output returned -1, while the successful retry gave me 0x8 showing the accessed bit were preserved.

the 10 intervals shown in the video is what I'll be talking about here now.
despite both workload performing the same number of writes, the concentrated workload accessed only the 2 previously mentioned pages, while the other workload accessed all 16 pages, it comes to show how different memory access patterns can affect the size of a programs working set.

An operating system could make use of this info to determine which pages should be considered for eviction based on usage, preserving the ones that are still being used.

Overall I was successfully able to implement pgaccess(), and get the correct results for the required tests and the workloads.
