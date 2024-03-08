Build memory manager and set up paging  
2 address: Virtual address & Physical address  

Virtual addresses:  
What we see in our code and these addresses do not directly go to the memory bus  
Need to be mapped to physical addresses by using memory management unit(MMU)  

Physical addresses:  
address put on the memory bus and then the data in that memory location is accesses  


In 64bit mode, we have 64 bits of virtual address space, but not all the virtual addresses are available to us, the valid address is the address with bits 63-48 being either all 1s/all 0s  
other values in the upper 16 bits with be considered as invalid address and cpu exception is generated.

In the memory map for our system in 64bit mode the user space and kernel space are the address apce available to us. The reserved addresses are the address range whre all the addresses are invalid addresses, which cannot be used.

Paging allows us to remap data into physical address space using fixed size blocks called physical pages. The page sizes the processor supports in 64bit mode includes 2megabytes pages and 4kilobytes pages. In our system we use 2megabytes pages so sthe memory address can be divided into different sets of pages. Page translation will use data structure called page translation table to translate virtual pages into physical pages(different or the same pages)

Memory page of physical memory simplied, from 0x80000, boot code, free space, reserved for hardware.  
Since rpi4 has at least 1g of memory, we will use the lower 1g of memory in the project. And within this range, we also have memory reserved for hardware such as video core, the size of which could vary depending on the configuration. We will set up paging and remap our kernel to the higher part of the virtual memory space. User programs will run in the lower part of the memory space, and reserved address area separates the kernel and user space.  
The translation table is hierarchical data structure which means we'll have several tables and the virtual address is broken into 4 pieces: uper 16 bits are either all 1s or all 0s

ALL 0s,the page global directory table is pointed to by a register called ttbr0(translation table base register)  
9bit PGD value is used as an index to locate the corresponding item in the table where each entry includes the address of the next level table.  
PUD as an index to locate the correct entry pointing to the next level table called page middle directory table where find the entry using PMD and the entry now points to the 2m physical pages, and the page offset is the offset into the page.  
*Note that the addresses used in the register and table entries are all physical addresses

ALL 1s, the page global directory table is pointed to by a register called ttbr1, same process.

Kernel will use ttbr1 register because kernel is located at higher part of the memory space, user programs will use ttbr0 since located at lower part of the memory space.

Table entries  
Setting up pagind is setting those entries, 4 table entries used for 2mb page translation   
1st entry(page global directory table address, 0(1), 1(0)) stored in register ttbr0/ttbr1, so we save the addres of the page global directory table to the register, bit 0 is valid bit, we should set it to 1, if the bit is 0 means the page table or page is not valid, and cpu exception occurs if we access it. Bit 1 means the entry is pointing to next level table/ physical page, if it's 0 then points to the next level table, 1 then points to 2m physical memory.  
2nd entry (page upper directory table address, 0, 1)  
3rd entry (page middle directory table address, 0, 1)
4th entry (2m physical page, 1(10), r(7), u(6), attr(2-4), 1(1), 1(0)) bits 2-4 attr specifies memory attribute it points to, actually the index in memory attribute indrection register. Bit 6 indicates whether or not the program in el0 can access the memory, if it's 1 then user program can access the memory, otherwise only the program in el1/higher can access. Bit 7 represents readonly/read&write, if it's 1 meaning the memory it points to is read only memory otherwise it's readable and writable. Bit 10 is accessed bit, set to 1 otherwise we will get an exception if we access the memory.

setup_vm and enable_mmu