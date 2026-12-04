# 操作系统实验报告

## 实验基本信息

| 项目 | 内容 |
| --- | --- |
| **实验名称** | Lab5：用户进程管理 |
| **小组成员** | 2411820-刘家文、2414004-王乐、2413994-陈宇凡 |
| **完成日期** | 2026-12-3 |
| **代码分支** | [OSlab / lab5](https://github.com/liujiawen2005/OSlab/tree/lab5) |
| **代码核对版本** | [4d9a39d](https://github.com/liujiawen2005/OSlab/commit/4d9a39d0e449d18b66cc2c30356b2521e4610bcc) |
| **代码目录** | [GitHub 源码](https://github.com/liujiawen2005/OSlab/tree/lab5/code) · [本地源码](../code/) |
| **演示评分** | `make grade` 共 13 个用例，每项的 `check result` 和 `check output` 均为 `OK`，截图总分为 **130/130** |

### 小组分工

| 成员 | 负责的练习或模块 |
| --- | --- |
| 2411820-刘家文 | 实验报告撰写与汇总，核对源码改动，整理测试截图和评分记录 |
| 2414004-王乐 | 模块一与模块四，负责系统调用入口和分发，以及进程退出、主动让出和终止 |
| 2413994-陈宇凡 | 模块二与模块三，负责第一个用户进程的创建和 ELF 装载，以及 `fork` 与地址空间复制 |

## 一、实验目的

1. 理解第一个用户进程的创建过程，掌握用户程序从内核镜像中的 ELF 到可在 U 态运行的进程映像所需的步骤。
2. 掌握 `ecall`、Trap、系统调用分发和 `sret` 之间的关系，理解参数传递、权限检查和返回值回填。
3. 理解 `fork`、`exec`、`exit`、`wait` 等操作如何改变进程状态、地址空间及父子关系。
4. 用源码、用户程序和自动评分结果对照检查系统调用、进程调度和资源回收。 [实验目的](http://oslab.mobisys.top/lab2026/_book/lab5/lab5_1_goals.html)

## 二、实验环境

| 项目 | 内容 |
| --- | --- |
| 目标架构 | RV64，使用 Sv39 分页 |
| 演示环境 | 截图中的 Linux 终端从 `/mnt/c/` 路径运行 `make grade` |
| 模拟平台 | Makefile 使用 `qemu-system-riscv64`、`-machine virt` 和 `-bios default`，以 `-kernel` 装载内核镜像 |
| 构建与评分 | `riscv64-unknown-elf-` 交叉工具链、GNU Make、Python 3、Shell，评分脚本通过 GDB 控制 QEMU |

### AI 工具使用情况

| 成员 | AI 编程工具 | 底层模型 | 备注 |
| --- | --- | --- | --- |
| 2414004-王乐 | Cursor | 豆包 | 提示词见功能模块一、四 |
| 2411820-刘家文 | codex | gpt-6 | 核对提示词见 4.5.4 节 |
| 2413994-陈宇凡 | Cursor | Claude Opus 5.5 | 提示词见功能模块二、三 |


## 三、实验整体逻辑分析

### 3.1 本章节的逻辑主线

Lab4 已经能让调度器从 `idleproc` 切换到内核线程 `initproc`。Lab5 在这套 PCB、调度和页表基础上，为用户程序建立独立的地址空间和用户栈。用户程序在 U 态执行，需要内核服务时通过 `ecall` 进入 S 态。内核在处理系统调用、异常或时钟中断后，从当前 Trap 帧恢复寄存器，返回用户态继续执行。若当前任务需要退出或让出 CPU，内核可在返回前先交给调度器。 [Lab5 练习](http://oslab.mobisys.top/lab2026/_book/lab5/lab5_2_1_exercises.html)

~~~text
内核初始化 → proc_init → idleproc 调度 initproc
  → init_main 创建 user_main → kernel_execve 加载用户 ELF
  → __trapret / sret 进入 U 态
  → 用户程序 ecall → Trap → syscall → 内核进程管理函数
  → 返回用户态，或调度其他进程
  → do_exit 保存退出状态 → 父进程 do_wait 回收资源
~~~

### 3.2 功能的逐步实现

1. **承接 Lab2、Lab3 和 Lab4。** 补入物理页初始化和分配、页表映射、内核线程管理与上下文切换。Lab5 的 `default_pmm_manager` 从空闲链表选择首个足够大的块，按实际代码属于 First Fit。
2. **建立用户态进入内核和返回的路径。** 从 U 态陷入时切到内核栈，系统调用从 Trap 帧读取参数。返回 U 态前将内核栈顶写到 `sscratch`，供下一次陷入使用。
3. **装载第一份用户程序。** 由内核线程 `user_main` 加载内嵌 ELF，完成段映射、BSS 清零、用户栈和入口设置。
4. **增加进程复制和生命周期管理。** 普通 `fork` 复制地址空间和线程现场，`exit`、`wait`、`yield` 和 `kill` 配合调度器完成退出、等待和主动让出。

### 3.3 与课程原始源码的对比

将课程原始 ZIP 中的 `lab5_new` 与 GitHub `lab5` 分支的 `code` 逐文件对照。双方各有 96 个文件，其中 11 个文件内容不同，核对用的提示词见 4.5.4 节。 [课程源码下载页](http://oslab.mobisys.top/lab2026/labcode.html) · [Lab5 原始代码包](http://oslab.mobisys.top/lab2026/lab5.zip)

| 改动文件 | 原始框架与本地实现的主要差异 |
| --- | --- |
| `kern/mm/default_pmm.c`、`kern/mm/pmm.c` | 补入物理页分配、页表映射操作，以及 Lab5 的 `copy_range()` |
| `kern/mm/vmm.c` | 实现 `dup_mmap()`，配合 `copy_range()` 复制 VMA 内的已有映射 |
| `kern/process/proc.c` | 补齐并衔接进程初始化、内核线程创建、用户 ELF 装载、进程复制和退出等待逻辑 |
| `kern/process/switch.S`、`kern/schedule/sched.c` | 补入 Lab4 的寄存器切换和可运行进程选择 |
| `kern/trap/trapentry.S`、`kern/trap/trap.c` | 补入 Trap 处理和恢复路径，支持 U/S 态返回、系统调用分派及返回用户态前的调度 |
| `kern/syscall/syscall.c` | 实现系统调用参数提取、编号校验、分派和结果回填 |
| `Makefile`、`tools/grade.sh` | 运行、调试和评分的 QEMU 装载方式改为 `-kernel`。评分脚本的用例与判定条件沿用课程代码 |

## 四、实验内容与实现


### 功能模块一：用户态系统调用

**负责人** 2414004-王乐。

#### 模块功能描述

- 核心函数为 `exception_handler()`、`syscall()`，以及 `sys_exit()`、`sys_fork()`、`sys_wait()`、`sys_exec()`、`sys_yield()`、`sys_kill()`、`sys_getpid()`、`sys_putc()` 和 `sys_pgdir()`。
- 用户库将调用号放进 `a0`、参数放进 `a1` 至 `a5`，再执行 `ecall`。`trap()` 暂时用 `current->tf` 指向本次 Trap 帧。`exception_handler()` 在处理 `CAUSE_USER_ECALL` 时先将 `epc` 加 4，再调用 `syscall()`。
- `syscall()` 检查编号范围和分发表中对应的函数指针，将处理结果写回 Trap 帧的 `a0`。无效编号返回 `-E_INVAL`。`sys_*()` 函数将寄存器参数转换为对应内核函数需要的类型，例如 `sys_wait()` 将 PID 和状态存储指针传给 `do_wait()`，由进程层校验指针。
- `SAVE_ALL` 和 `RESTORE_ALL` 使用一致的栈布局。由 U 态进入 Trap 时，`sscratch` 提供内核栈指针。返回 U 态前，根据保存的 `SPP` 设置 `sscratch`，再恢复 `sstatus`、`sepc` 和通用寄存器。 [用户调用封装](../code/user/libs/syscall.c) · [系统调用分派](../code/kern/syscall/syscall.c) · [Trap 入口与返回](../code/kern/trap/trapentry.S)

#### 最终提示词（四段式）

王乐先推导用户态参数传递和返回现场，再用 Trap 帧与系统调用断言核对这些判断。

~~~text
[PROMPT]
**任务** 审阅 kern/trap/trap.c、kern/syscall/syscall.c 和 kern/trap/trapentry.S，核对 ecall 进入内核、分派、结果回填及返回用户态的顺序。

**我的思考**
1. 我在 user/libs/syscall.c 看到内联汇编依次把调用号装入 a0、参数装入 a1–a5，
   ecall 之后用 sd a0 把返回值写回 C 变量。因此内核侧必须从 Trap 帧的
   gpr.a0 取编号、从 gpr.a1–a5 取参数，并把结果写回 gpr.a0。
2. ecall 是 4 字节指令。我判断 epc 必须在分派之前加 4：copy_thread() 会整份
   复制 Trap 帧，如果先分派后改 epc，子进程恢复时 sepc 仍指向同一条 ecall，
   会再次陷入。
3. libs/unistd.h 的编号是 1、2、3、4、5、10、11、12、17…31，并不连续；
   syscalls[] 用指定下标初始化，空档（如 SYS_clone=5、SYS_sleep=11）会是
   空指针。因此查表必须同时检查编号范围和表项非空，否则会跳到地址 0。
   非法编号应返回 -E_INVAL。
4. 返回 U 态时，sscratch 应保存“本次 Trap 帧之上的内核栈顶”
   （sp + 36*REGBYTES），下一次从 U 态陷入时 SAVE_ALL 才能靠
   csrrw sp, sscratch, sp 换到内核栈。若返回前不写回，下一次陷入会把
   用户栈当内核栈继续压栈。
5. 我对 sys_wait 的用户指针校验位置存疑：应在 sys_wait 里调用
   user_mem_check，还是交给 do_wait？我倾向于交给 do_wait，因为只有
   进程层同时知道“指针是否可写”和“子进程是否存在”，也能避免两处校验
   口径不一致。请你按代码结构判断并说明理由。
6. sys_exec 从 arg[0..3] 取出名称、长度、ELF 地址和大小。首个用户程序走
   kernel_execve，内嵌 ELF 的地址和大小由 KERNEL_EXECVE 提供。请核对这两条
   路径，以及 do_execve 和 load_icode 实际检查了哪些参数。

**请核对** 逐条核对寄存器传参、epc 更新、表项检查、sscratch 和用户参数校验。说明 getpid、forktest 及非法调用号测试实际能验证的内容。

[RELY]
// 宏定义（libs/unistd.h、libs/riscv.h、kern/mm/mmu.h、libs/error.h）
SYS_exit 1、SYS_fork 2、SYS_wait 3、SYS_exec 4、SYS_clone 5、
SYS_yield 10、SYS_sleep 11、SYS_kill 12、SYS_getpid 18、
SYS_putc 30、SYS_pgdir 31
CLONE_VM 0x00000100
CAUSE_USER_ECALL 0x8、SSTATUS_SPP 0x00000100、SSTATUS_SPIE 0x00000020、
SSTATUS_SIE 0x00000002、SSTATUS_SUM 0x00040000、REGBYTES 8
E_INVAL 3、E_BAD_PROC 2、E_KILLED 9

// 数据结构（kern/trap/trap.h）
struct pushregs {
    uintptr_t zero, ra, sp, gp, tp, t0, t1, t2, s0, s1,
              a0, a1, a2, a3, a4, a5, a6, a7,
              s2, s3, s4, s5, s6, s7, s8, s9, s10, s11, t3, t4, t5, t6;
};
struct trapframe {
    struct pushregs gpr;
    uintptr_t status;   // 进入 Trap 时的 sstatus
    uintptr_t epc;      // 进入 Trap 时的 sepc
    uintptr_t tval;     // stval
    uintptr_t cause;    // scause
};

// 可用的全局变量与函数
current、current->tf、current->pid、current->need_resched、
current->flags、PF_EXITING
do_exit(int)、do_fork(uint32_t clone_flags, uintptr_t stack,
struct trapframe *tf)、do_wait(int pid, int *code_store)、
do_execve(const char *name, size_t len, unsigned char *binary, size_t size)、
do_yield(void)、do_kill(int pid)
cputchar(int)、print_pgdir(void)、
user_mem_check(struct mm_struct *mm, uintptr_t addr, size_t len, bool write)、
trap_in_kernel(struct trapframe *tf)、print_trapframe(struct trapframe *tf)、
schedule(void)

[GUARANTEE]
核对涉及的接口
```c
void exception_handler(struct trapframe *tf);          // kern/trap/trap.c
void syscall(void);                                    // kern/syscall/syscall.c
static int sys_exit(uint64_t arg[]);
static int sys_fork(uint64_t arg[]);
static int sys_wait(uint64_t arg[]);
static int sys_exec(uint64_t arg[]);
static int sys_yield(uint64_t arg[]);
static int sys_kill(uint64_t arg[]);
static int sys_getpid(uint64_t arg[]);
static int sys_putc(uint64_t arg[]);
static int sys_pgdir(uint64_t arg[]);
```

逐条输出文字判断、源码位置、边界条件与可用于验证的测试。

[SPECIFICATION]

## exception_handler
**Pre-Condition**:
- tf 指向已经保存的 Trap 帧，tf->cause 由硬件填入；current 可能为 NULL
  （内核早期）。
- lab3 的时钟、软中断、断点、缺页和非法指令分支已经存在。

**Post-Condition**:
- 用户态 ecall 处理完后，tf->epc 指向该 ecall 的下一条指令，
  tf->gpr.a0 保存系统调用的结果；其他寄存器按调用约定不被破坏。
- 不属于本练习的异常分支保持原有行为。

**Case 1**（CAUSE_USER_ECALL）：先让 epc 增加 4，再进入系统调用分派；
分派完成后返回，由 trap() 和 __trapret 统一恢复现场。
**Case 2**（U 态访存/取指异常、非法指令）：按现有约定结束当前进程
（-E_KILLED），不得回到同一条故障指令。
**Case 3**（S 态同类异常）：打印 Trap 帧并 panic，避免内核在错误状态下继续。
**Case 4**（断点、非对齐、其他异常）：保持既有处理，不因本次修改改变
epc 的推进方式。

**Requirements**:
- epc += 4 必须发生在分派之前，并且只对 ecall 执行一次。
- 不得在 exception_handler 内直接恢复寄存器或执行 sret。

## syscall
**Pre-Condition**:
- current != NULL，current->tf 指向本次用户态 Trap 帧；a0 为调用号，
  a1–a5 为参数（未用参数可为任意值）。

**Post-Condition**:
- 合法调用：调用对应处理函数，并把返回值写入 tf->gpr.a0。
- 非法调用：不产生任何进程或内存副作用，tf->gpr.a0 为 -E_INVAL。

**Case 1**（编号在 [1, NUM_SYSCALLS) 且表项非空）：把 a1–a5 取到参数
数组后调用，返回值回填 a0。
**Case 2**（编号越界，或表项为空）：直接回填 -E_INVAL，不调用任何处理函数。
**Case 3**（处理函数返回负错误码）：原样回填。

**Requirements**:
- 参数数组长度与用户库 MAX_ARGS（5）一致；a0 不能同时作为编号和参数。
- 用户指针的合法性由真正使用它的 do_* 函数检查，syscall 只负责搬运。

## sys_* 的共同规格
**Pre-Condition**:
- 参数已按用户库约定放在 arg[0]–arg[4]；涉及进程的操作要求 current 有效。

**Post-Condition**:
- 每个函数返回对应内核函数的结果或明确的负错误码，不改变与本次调用无关的
  进程状态。

**Case 1**：sys_exit 交给 do_exit，正常情况下不返回；sys_fork 以当前
Trap 帧和 tf->gpr.sp 调用 do_fork(0, ...)；sys_wait 把 pid 和状态指针交给
do_wait。
**Case 2**（接口分派）：sys_exec 将调用者提供的名称、长度、ELF 地址和大小
转给 do_execve。当前实现检查名称的地址范围，load_icode 未使用 size 检查
整个 ELF 的文件边界。其余 sys_* 按各自接口分派。
**Case 3**：sys_getpid 返回 current->pid；sys_putc 输出字符后返回 0；
sys_pgdir 打印页表后返回 0。

**Requirements**:
- 不在 sys_* 层重复做进程状态判断。
- 任何会改变进程状态的调用都必须经过 do_* 层，保持“分发层只搬参数”的分层。
~~~

#### 实现迭代与验证

`epc` 的调整必须在分派前完成。`fork` 会复制当前 Trap 帧，先调整才能保证子进程恢复时从 `ecall` 后的指令继续。注入测试直接检查 `getpid` 的返回值、非法调用号和 `epc` 从 `0x1000` 到 `0x1004` 的变化。 [系统调用测试](../code/tools/test_lab5.c)

### 功能模块二：创建与加载第一个用户进程

**负责人** 2413994-陈宇凡。

#### 模块功能描述

- 核心函数为 `alloc_proc()`、`kernel_thread()`、`init_main()`、`user_main()`、`kernel_execve()`、`do_execve()`、`load_icode()` 和 `do_wait()`。
- `alloc_proc()` 初始化 PCB，`kernel_thread()` 设置内核线程启动所需的 Trap 帧。`init_main()` 创建过渡线程 `user_main`，自己用 `do_wait(0, NULL)` 等待并回收子进程。普通启动时 `user_main()` 选择内嵌的 `exit` 程序，评分构建由 `TEST` 指定要执行的程序。
- `do_execve()` 检查并复制进程名。当前进程已有用户地址空间时，先切回启动页表并减少旧 `mm` 的引用计数，再装入新程序。进程 PID 保持原值，进程映像由新 ELF 替换。
- `load_icode()` 创建 `mm_struct` 和根页表，为 `PT_LOAD` 段建立 VMA，并按段属性设置页权限，将 `p_filesz` 对应字节逐页拷贝，然后将 `p_memsz` 超出文件数据的部分清零。用户栈建立读写 VMA，顶部预先映射 4 个物理页。
- 装载后将根页表写入 `satp`，将 `tf.gpr.sp` 设为 `USTACKTOP`、`tf.epc` 设为 ELF 入口，并清除 `SPP`。`kernel_execve()` 指向准备好的 Trap 帧，跳到 `__trapret`，随后 `sret` 开始执行 U 态程序。 [装载与运行实现](../code/kern/process/proc.c)

#### 最终提示词（四段式）

陈宇凡先梳理首个用户进程的启动链，再检查 ELF 段跨页、栈映射和首次返回 U 态的条件。

~~~text
[PROMPT]
**任务** 审阅 kern/process/proc.c 中首个用户进程装载和启动的链路，核对 PCB、ELF、Trap 帧和父进程等待的衔接。

**我的思考**
1. Makefile 用 --format=binary 把每个用户 ELF 作为数据链接进 bin/kernel，
   符号名是 _binary_obj___user_<name>_out_start/_size；KERNEL_EXECVE(x)
   宏把 #x 和这两个符号展开。user_main 在定义 TEST 时用
   KERNEL_EXECVE2(TEST, TESTSTART, TESTSIZE)，否则执行 exit。所以
   “第一个用户程序”不是从磁盘读的，load_icode 的入参是内核镜像内的地址。
2. proc_init 创建以 init_main 为入口的内核线程，init_main 再用
   kernel_thread(user_main, ...) 创建过渡线程，user_main 调用
   kernel_execve 把自己变成用户进程。kernel_execve 不能只调用 do_execve
   后普通返回，因为那会回到 user_main 的内核栈继续执行；它必须把 sp 指向
   current->tf 再跳 __trapret，让 RESTORE_ALL + sret 用新的 Trap 帧进入
   U 态。
3. load_icode 要为每个 PT_LOAD 段建 VMA，再按页拷贝 p_filesz 字节、
   把 p_memsz 的剩余部分清零。段的文件数据可能在一页中间结束、内存范围
   延伸到下一页，所以我认为必须按页计算 off = start - la 和本页可拷贝
   长度，不能整段 memcpy 或 memset。
4. 用户栈：USTACKTOP = USERTOP = 0x80000000，USTACKSIZE = 256*PGSIZE。
   我判断 VMA 覆盖整个栈区，但只预先映射顶部 4 页；tf.gpr.sp = USTACKTOP，
   tf.epc = e_entry。SPP 选择 sret 的目标特权级，SPIE 提供恢复后的 SIE，
   SUM 控制 S 态对用户数据页的访问。当前代码清 SPP 并置 SPIE 和 SUM。
5. 从用户态调用 do_execve 时，切换页表会影响原地址空间中的进程名。我认为要在
   切换前用 user_mem_check 校验，并复制到内核栈上的局部数组；旧 mm 要在
   切回启动页表后再减引用，PID 保持不变。
6. do_wait 的 code_store 是可写用户指针，必须在睡眠前校验；找到僵尸子进程
   后，exit_code 要在回收内核栈和 PCB 之前取出；unhash_proc 和
   remove_links 要在关中断区间内完成，否则 init_main 的进程数和空闲页断言
   会失败。
7. 我不确定 alloc_proc 为什么要把 pgdir 设成 boot_pgdir_pa：是必须在分配时
   就设，还是等 copy_mm/load_icode 再设？请结合 do_execve、do_exit 和
   proc_run 的调用顺序回答。

**请核对** 逐条核对我的判断。用一个跨页段推演文件部分与 BSS 的边界，说明 hello、testbss、badarg 各自的验证范围。

[RELY]
// 宏与常量（libs/elf.h、kern/mm/memlayout.h、kern/mm/mmu.h、libs/riscv.h）
ELF_MAGIC 0x464C457F、ELF_PT_LOAD 1、ELF_PF_X 1、ELF_PF_W 2、ELF_PF_R 4
USERTOP/USTACKTOP 0x80000000、USTACKSIZE 256*PGSIZE、
UTEXT 0x00800000、USERBASE 0x00200000
PGSIZE 4096、KSTACKPAGE 2、KSTACKSIZE 2*PGSIZE
PTE_V 0x001、PTE_R 0x002、PTE_W 0x004、PTE_X 0x008、PTE_U 0x010、
PTE_USER = PTE_R|PTE_W|PTE_X|PTE_U|PTE_V
SSTATUS_SPP 0x00000100、SSTATUS_SPIE 0x00000020、SSTATUS_SUM 0x00040000
VM_READ 1、VM_WRITE 2、VM_EXEC 4、VM_STACK 8
PROC_NAME_LEN 15、MAX_PROCESS 4096、MAX_PID 8192
PROC_UNINIT/PROC_SLEEPING/PROC_RUNNABLE/PROC_ZOMBIE、WT_CHILD、PF_EXITING 1
E_INVAL 3、E_NO_MEM 4、E_INVAL_ELF 8、E_BAD_PROC 2、E_KILLED 9

// 数据结构（libs/elf.h、kern/process/proc.h）
struct elfhdr {
    uint32_t e_magic; uint8_t e_elf[12];
    uint16_t e_type, e_machine; uint32_t e_version;
    uint64_t e_entry, e_phoff, e_shoff; uint32_t e_flags;
    uint16_t e_ehsize, e_phentsize, e_phnum, e_shentsize, e_shnum, e_shstrndx;
};
struct proghdr {
    uint32_t p_type, p_flags;
    uint64_t p_offset, p_va, p_pa, p_filesz, p_memsz, p_align;
};
struct proc_struct {
    enum proc_state state; int pid; int runs; uintptr_t kstack;
    volatile bool need_resched;
    struct proc_struct *parent; struct mm_struct *mm; struct context context;
    struct trapframe *tf; uintptr_t pgdir; uint32_t flags; char name[16];
    list_entry_t list_link, hash_link; int exit_code; uint32_t wait_state;
    struct proc_struct *cptr, *yptr, *optr;
};

// 可用的宏与函数
KERNEL_EXECVE(x)、KERNEL_EXECVE2(x, xstart, xsize)、
__KERNEL_EXECVE(name, binary, size)
current、boot_pgdir_pa、nr_free_pages()、kallocated()、kmalloc()、kfree()
mm_create、mm_destroy、setup_pgdir、mm_map、mm_count_inc、
pgdir_alloc_page(pgdir, la, perm)、page2kva、alloc_page、free_page、
get_pid、hash_proc、set_links、remove_links、unhash_proc、find_proc、
set_proc_name、do_fork、do_exit、wakeup_proc、schedule、lsatp、flush_tlb、
user_mem_check、setup_kstack、put_kstack、copy_thread、forkret、
kernel_thread_entry

[GUARANTEE]
核对涉及的接口
```c
static struct proc_struct *alloc_proc(void);        // kern/process/proc.c
int kernel_thread(int (*fn)(void *), void *arg, uint32_t clone_flags);
static int init_main(void *arg);
static int user_main(void *arg);
int do_wait(int pid, int *code_store);
int do_execve(const char *name, size_t len, unsigned char *binary, size_t size);
static int kernel_execve(const char *name, unsigned char *binary, size_t size);
static int load_icode(unsigned char *binary, size_t size);
```

逐条输出文字判断、源码位置、边界条件与可用于验证的测试。

[SPECIFICATION]

## alloc_proc
**Pre-Condition**:
- 无；proc_init 在初始化 proc_list 和 hash_list 之后首次调用它。

**Post-Condition**:
- 返回一个可直接使用的 PCB；未使用字段已清零；state=PROC_UNINIT、pid=-1、
  pgdir=boot_pgdir_pa；分配失败返回 NULL。

**Case 1**（分配成功）：清零 PCB，设置初始状态、无效 pid 和启动页表。
**Case 2**（分配失败）：返回 NULL，不修改任何全局状态。

**Requirements**:
- 只初始化 PCB 自身字段，不修改 proc_list、hash_list 和 nr_process。

## kernel_thread
**Pre-Condition**:
- fn 为内核函数入口；arg 传给 fn；clone_flags 可以为 0。

**Post-Condition**:
- 返回新线程 pid（>0）；新线程第一次被调度时从 kernel_thread_entry 开始，
  以 fn 为入口、arg 为参数；不复制当前用户地址空间。

**Case 1**（do_fork 成功）：返回子线程 pid，子线程进入 RUNNABLE。
**Case 2**（do_fork 失败）：返回负错误码，不遗留 PCB 和内核栈。

**Requirements**:
- 新线程从 S 态入口开始，返回前不能依赖调用者的栈；s0/s1 分别携带 fn/arg；
  构造的 status 要允许从 S 态返回。

## init_main / user_main
**Pre-Condition**:
- 两者都作为内核线程运行；init_main 是 initproc 的入口，user_main 是过渡线程。

**Post-Condition**:
- init_main 创建 user_main，并持续等待和回收子进程，直到没有子进程；
  随后核对进程数和内存计数后返回。
- user_main 选择要执行的用户程序并进入 U 态，正常情况下不返回。

**Case 1**（普通构建）：user_main 执行内嵌的 exit 程序。
**Case 2**（评分构建）：user_main 执行 TEST 指定的程序。
**Case 3**（kernel_execve 失败）：panic，避免进入不确定状态。

**Requirements**:
- init_main 必须用 do_wait(0, NULL) 循环等待，不能提前返回。

## load_icode
**Pre-Condition**:
- current->mm == NULL；binary 指向内核镜像内的 ELF；size 为镜像大小。

**Post-Condition**:
- 当前进程拥有新的 mm 和用户页表；每个 PT_LOAD 段都有对应 VMA 和页映射；
  用户栈 VMA 覆盖 [USTACKTOP-USTACKSIZE, USTACKTOP)，顶部 4 页已映射；
  satp 指向新页表；Trap 帧的 gpr.sp=USTACKTOP、epc=e_entry、status
  清除 SPP 并置 SPIE 和 SUM。

**Case 1**（成功）：建立映射、装载段、设置 Trap 帧。
**Case 2**（ELF 魔数错误，或 p_filesz > p_memsz）：返回 -E_INVAL_ELF，
  释放已申请的 mm、页目录和页。
**Case 3**（内存不足）：返回 -E_NO_MEM，释放本次已建立的映射。
**Case 4**（current->mm 非空）：panic，说明调用顺序错误。

**Requirements**:
- 文件数据按页拷贝，跨页时分别计算页内偏移和本页长度。
- [p_va+p_filesz, p_va+p_memsz) 必须清零。
- ELF 段按段标志设置 VMA 和页权限，用户页带 PTE_U。用户栈 VMA 标为读写，
  顶部四页按 PTE_USER 映射，该宏也包含 PTE_X。

## do_execve
**Pre-Condition**:
- current 可能已有 mm。name 和 len 由调用者提供，内嵌程序的名称来自内核，
  用户调用提供的名称按当前地址空间检查。名称按 PROC_NAME_LEN 截断。

**Post-Condition**:
- 旧 mm 引用减一，归零时释放；当前进程装入新程序；进程名已更新；PID 不变。

**Case 1**（name 校验失败）：返回 -E_INVAL，不修改地址空间和进程名。
**Case 2**（load_icode 失败）：结束当前进程。
**Case 3**（成功）：返回 0。

**Requirements**:
- 先切回启动页表再释放旧 mm；name 在切换页表前复制到内核栈。

## kernel_execve
**Pre-Condition**:
- current->tf 指向可写的 Trap 帧，name 和 binary 来自内嵌程序装载路径。

**Post-Condition**:
- do_execve 成功时不返回，执行流经 __trapret 进入 U 态；失败时返回负错误码，
  不进入 U 态。

**Case 1**（do_execve 失败）：返回负错误码给调用者。
**Case 2**（成功）：把 sp 切到当前 Trap 帧并跳转。

**Requirements**:
- 成功时通过 Trap 返回路径进入 U 态。

## do_wait
**Pre-Condition**:
- current 有效，code_store 为可选的退出码存储地址，由 do_wait 校验。

**Post-Condition**:
- 成功回收一个僵尸子进程并返回 0，退出码写入 code_store；没有子进程
  返回 -E_BAD_PROC；指针非法返回 -E_INVAL；等待中被 kill 则以 -E_KILLED
  退出。

**Case 1**（pid>0）：只等待指定子进程。
**Case 2**（pid=0）：等待任一子进程。
**Case 3**（有子进程但都未退出）：父进程睡眠 WT_CHILD，被唤醒后重新检查。
**Case 4**（找到僵尸）：取出 exit_code，摘除进程链表和哈希表，回收内核栈
  和 PCB。

**Requirements**:
- 睡眠前校验 code_store；链表和哈希表修改必须在关中断区间；先取
  exit_code 再释放资源；不得等待 idleproc 或 initproc。
~~~

#### 实现迭代与验证

装载过程分别处理 ELF 入口、页内偏移、跨页拷贝和 BSS 清零。`hello` 检查用户程序输出及进程号，`testbss` 先检查静态数组初始值为零，再检查数组读写。当前装载器对课程内嵌映像检查 ELF 魔数和段大小关系，参数 `size` 在 `load_icode()` 中未用于完整的文件边界校验。 [对应测试](../code/user/testbss.c) · [评分脚本](../code/tools/grade.sh)

#### 用户 ELF 的构建与装载

编译时，Makefile 用 `tools/user.ld` 将用户程序链接成独立的 ELF，再通过 `--format=binary` 作为数据链接进 `bin/kernel`。QEMU 加载内核镜像时，这些 ELF 字节随内核一起进入内存。随后 `user_main()` 根据链接符号取得 ELF 在内存中的位置，由 `load_icode()` 建用户映射、把可加载段装到目标虚拟地址，再设置用户态入口。预先进入内存的是 **ELF 文件字节**，用户进程的地址空间在执行 `load_icode()` 时建立。 [构建规则](../code/Makefile) · [第一个用户进程](http://oslab.mobisys.top/lab2026/_book/lab5/lab5_3_4_first_user.html)

常用操作系统的 `exec` 通常通过文件系统打开可执行文件，设置进程映像，并可在访问页面时按需读入。Lab5 将固定的测试程序随内核镜像加载，能在文件系统和按需分页建立之前先验证 ELF 装载、U/S 态切换和进程生命周期。

### 功能模块三：复制用户进程

**负责人** 2413994-陈宇凡。

#### 模块功能描述

- 核心函数为 `do_fork()`、`copy_mm()`、`dup_mmap()` 和 `copy_range()`。
- `do_fork()` 分配 PCB、内核栈并设置父进程，调用 `copy_mm()` 和 `copy_thread()`，再分配 PID、挂接进程表及父子关系，最后唤醒子进程。失败路径按资源的申请顺序逆向清理。
- `copy_mm()` 根据 `CLONE_VM` 决定是否共享 `mm`。普通用户 `fork` 由 `sys_fork()` 传入 `0`，会为子进程建立自己的根页表。`dup_mmap()` 复制 VMA 的范围和权限，再用 `copy_range(..., 0)` 为已有的有效映射申请独立物理页、复制 4 KiB 内容，并建立同一虚拟地址的映射。
- `copy_thread()` 复制 Trap 帧并将子进程的 `a0` 设为 `0`。父进程通过系统调用分发得到 `do_fork()` 返回的子进程 PID。两者从同一个调用后的地址继续执行，可以按返回值选择各自的分支。 [进程复制与现场](../code/kern/process/proc.c) · [VMA 复制](../code/kern/mm/vmm.c) · [物理页复制](../code/kern/mm/pmm.c)

#### 最终提示词（四段式）

陈宇凡把普通 fork 拆成 VMA、物理页和 Trap 帧三个部分，重点核对父子返回值及失败时的清理责任。

~~~text
[PROMPT]
**任务** 审阅 kern/process/proc.c、kern/mm/vmm.c 和 kern/mm/pmm.c 中的普通 fork，检查创建、复制和首次返回的关系。

**我的思考**
1. fork 的对外语义是父进程得到子进程 PID、子进程返回 0，两者从同一个返回点
   继续；普通 fork 的虚拟地址相同、数据独立。因此子进程的 Trap 帧必须把 a0
   清 0，父进程的 a0 由 do_fork 的返回值经 syscall 回填。
2. copy_mm 有两条路径：CLONE_VM 共享同一 mm（内核线程），否则新建 mm 和
   页目录再复制。共享时只增加引用计数，不复制页；复制路径失败时，必须按
   申请顺序逆向释放页目录、已复制页和 mm。
3. 一个 VMA 覆盖多页，但其中可能有尚未映射的页，例如用户栈 VMA 覆盖
   1 MiB，实际只映射顶部 4 页。因此 copy_range 只能复制有效页表项，遇到
   空页表项要跳过，不能为它分配新页。
4. copy_range 不能把整个旧 PTE 直接当权限传给 page_insert：PTE 里有物理
   页号和有效位，权限位只能取 PTE_U|PTE_R|PTE_W|PTE_X。share=false 时要
   复制 4 KiB 内容；page_insert 失败要释放刚分配的页；share=true 时由
   page_insert 增加引用计数。
5. do_fork 的资源顺序是 PCB → 内核栈 → mm → PID/进程树，失败清理必须
   反序；copy_thread 要在 copy_mm 之后、挂接进程树之前完成，保证子进程
   第一次被调度时现场完整。
6. 我不确定 dup_mmap 是否必须按链表的逆序复制：插入本身按地址排序，逆序
   看起来不影响结果。如果顺序不影响正确性，请说明现有代码为什么仍用
   list_prev。
7. do_fork 成功后只唤醒子进程而不立即切换，我判断这是把调度时机交给
   调度器；请确认子进程在被调度前不会看到不完整的 tf/context。

**请核对** 按资源归属推演内存申请中途失败的场景，再核对 forktest、exit 和 badarg 的验证范围。

[RELY]
// 宏定义（libs/unistd.h、kern/mm/mmu.h、kern/mm/vmm.h、kern/process/proc.h）
CLONE_VM 0x00000100、CLONE_THREAD 0x00000200
PGSIZE 4096、PTSIZE 2*1024*1024、NPTEENTRY 512
PTE_V 0x001、PTE_R 0x002、PTE_W 0x004、PTE_X 0x008、PTE_U 0x010
VM_READ 1、VM_WRITE 2、VM_EXEC 4、VM_STACK 8
PROC_UNINIT/PROC_SLEEPING/PROC_RUNNABLE/PROC_ZOMBIE
WT_CHILD、WT_INTERRUPTED 0x80000000、PF_EXITING 1
E_NO_MEM 4、E_NO_FREE_PROC 5、E_INVAL 3

// 数据结构（kern/process/proc.h、kern/mm/vmm.h、kern/mm/memlayout.h）
struct proc_struct { ... state、pid、kstack、need_resched、parent、mm、
  context、tf、pgdir、flags、name、list_link、hash_link、exit_code、
  wait_state、cptr/yptr/optr ... };
struct mm_struct { list_entry_t mmap_list; struct vma_struct *mmap_cache;
  pde_t *pgdir; int map_count; void *sm_priv; int mm_count; lock_t mm_lock; };
struct vma_struct { struct mm_struct *vm_mm; uintptr_t vm_start, vm_end;
  uint32_t vm_flags; list_entry_t list_link; };
struct context { uintptr_t ra, sp, s0..s11; };
struct Page { int ref; uint64_t flags; unsigned int property;
  list_entry_t page_link, pra_page_link; uintptr_t pra_vaddr; };

// 可用的全局变量与函数
current、idleproc、initproc、proc_list、nr_process、boot_pgdir_pa
mm_create、mm_destroy、setup_pgdir、mm_count_inc、mm_count_dec、
vma_create、insert_vma_struct、lock_mm、unlock_mm、find_vma、mm_map
get_pte、page_insert、page_remove、pte2page、page2kva、page2pa、
alloc_page、free_page、page_ref、page_ref_inc、page_ref_dec、set_page_ref
set_links、remove_links、hash_proc、unhash_proc、get_pid、find_proc
setup_kstack、put_kstack、copy_thread、forkret、wakeup_proc、schedule
local_intr_save、local_intr_restore、lsatp、flush_tlb、user_mem_check

[GUARANTEE]
核对涉及的接口
```c
int do_fork(uint32_t clone_flags, uintptr_t stack,
            struct trapframe *tf);                       // kern/process/proc.c
static int copy_mm(uint32_t clone_flags, struct proc_struct *proc);
int dup_mmap(struct mm_struct *to, struct mm_struct *from); // kern/mm/vmm.c
int copy_range(pde_t *to, pde_t *from, uintptr_t start,
               uintptr_t end, bool share);                // kern/mm/pmm.c
```

逐条输出文字判断、源码位置、边界条件与可用于验证的测试。

[SPECIFICATION]

## do_fork
**Pre-Condition**:
- current 有效；stack 为用户栈指针或 0；tf 为父进程当前 Trap 帧。

**Post-Condition**:
- 成功返回子进程 pid（>0）；子进程拥有独立 PCB、内核栈、mm（普通 fork）
  或共享 mm（CLONE_VM），已挂入进程链表和哈希表并置 RUNNABLE；失败返回
  负错误码，且不遗留已申请资源。

**Case 1**（进程数达到 MAX_PROCESS）：返回 -E_NO_FREE_PROC，不分配资源。
**Case 2**（PCB、内核栈或 mm 准备失败）：释放此前已申请的资源，返回负错误码。
**Case 3**（成功）：设置 PID、挂接进程树、唤醒子进程并返回其 pid。

**Requirements**:
- PID 分配和进程关系修改在关中断区间完成。
- copy_thread 必须在子进程可被调度前完成。
- 父进程返回值与子进程 a0 分别为 pid 和 0。

## copy_mm
**Pre-Condition**:
- current->mm 可能为 NULL（内核线程）；proc 已分配 PCB 和内核栈。

**Post-Condition**:
- 父进程的 mm 为空时，子进程沿用启动页表。普通 fork 获得独立地址空间且
  初始页内容一致。CLONE_VM 共享同一 mm 并增加引用计数。

**Case 1**（current->mm == NULL）：直接返回 0，proc->mm 保持 NULL。
**Case 2**（CLONE_VM）：mm 引用加一，不创建页目录、不复制页。
**Case 3**（复制路径）：新建 mm 和页目录，调用 dup_mmap 复制 VMA 和页。
**Case 4**（复制失败）：释放本次创建的页目录、页和 mm，返回 -E_NO_MEM。

**Requirements**:
- 复制期间锁住父进程的 mm。
- 失败后不能留下半建地址空间或泄漏物理页。

## dup_mmap
**Pre-Condition**:
- to 是只有页目录的空 mm；from 有若干已排序、互不重叠的 VMA。

**Post-Condition**:
- to 拥有与 from 相同范围和权限的 VMA；每个有效映射对应独立物理页，
  内容相同。

**Case 1**（正常 VMA）：复制 VMA 描述，再按页复制有效映射。
**Case 2**（VMA 创建或页复制失败）：返回 -E_NO_MEM，已复制的部分由调用者
  统一清理。

**Requirements**:
- 保持 VMA 区间有序、互不重叠。
- 只复制有效页表项，未映射的地址不分配页。

## copy_range
**Pre-Condition**:
- start、end 页对齐且位于用户地址范围；from 为父页表，to 为目标页表。

**Post-Condition**:
- [start, end) 内 from 的有效映射在 to 中建立同虚拟地址的映射；
  share=false 时内容相同但物理页独立；share=true 时共享同一物理页并增加
  引用计数。

**Case 1**（缺少下级页表）：跳到下一页表覆盖区间。遇到无效的叶页表项时逐页跳过。
**Case 2**（share=false 且分配新页）：复制 4 KiB 内容后插入目标页表。
**Case 3**（分配失败）：返回 -E_NO_MEM，已建立的映射由调用者清理。
**Case 4**（page_insert 失败）：share=false 时释放新页，返回 -E_NO_MEM。

**Requirements**:
- 只复制有效 PTE；权限位只取 PTE_U|PTE_R|PTE_W|PTE_X。
- 不因为某个 VMA 覆盖该地址就假定它已映射。
~~~

#### 实现迭代与验证

实现中分别处理 VMA 元数据和实际页映射。父进程的 VMA 即使覆盖某段地址，其中也可能有尚未映射的页面，`copy_range()` 只复制有效页表项。`forktest` 验证多次创建子进程、执行及回收，`exit` 验证父子分支及等待返回。 [fork 测试](../code/user/forktest.c)

### 功能模块四：退出、让出与终止

**负责人** 2414004-王乐。

#### 模块功能描述

- 核心函数为 `do_exit()`、`do_yield()`、`do_kill()`，与 `do_wait()`、`schedule()` 和 `trap()` 配合。
- `do_exit()` 先切到启动页表，减少当前 `mm` 的引用计数并在归零后释放，再保存退出码、将进程设为 `PROC_ZOMBIE`。如果父进程在等待子进程就唤醒它，尚存的子进程由 `initproc` 接管，最后调用调度器离开当前执行流。
- `do_wait()` 先检查退出码存放地址能否写入。若存在目标子进程但尚未退出，父进程进入 `PROC_SLEEPING` 并设置 `WT_CHILD`。找到僵尸子进程后取出退出码，从链表和哈希表摘除，回收其内核栈及 PCB。
- `do_yield()` 设置当前进程的 `need_resched`。`do_kill()` 给目标进程标记 `PF_EXITING`，并按等待状态决定是否唤醒。时钟中断也可设置 `need_resched`，`trap()` 在返回用户态前根据标志决定退出或重新调度。`spin` 的子进程持续运行时，父进程因此仍有机会重新获得 CPU 并发起终止请求。 [进程控制](../code/kern/process/proc.c) · [Trap 返回前的处理](../code/kern/trap/trap.c)

#### 最终提示词（四段式）

王乐先从退出时仍在使用自身内核栈推导回收顺序，再检查退出、等待与调度的配合。

~~~text
[PROMPT]
**任务** 审阅 do_exit、do_yield、do_kill 的状态更新，以及它们与 do_wait、schedule 和 Trap 返回路径的关系。

**我的思考**
1. do_exit 运行在自己的内核栈上，不能在退出路径里释放自己的内核栈。所以
   资源回收要分两段：退出时释放用户地址空间并把 PCB 标成 ZOMBIE、保存
   exit_code；父进程 do_wait 再回收内核栈和 PCB。这一点我在读 do_wait 的
   回收顺序时确认过。
2. 释放当前 mm 前必须先 lsatp(boot_pgdir_pa) 并刷新 TLB，否则页表被释放后
   CPU 还在用它。引用计数归零时才真正释放。
3. 退出时要处理两类关系：父进程若在 WT_CHILD 上睡眠则唤醒；尚未退出的
   子进程和已成为僵尸的子进程都过继给 initproc。若过继的子进程已成僵尸且
   initproc 在 WT_CHILD 上等待，就唤醒它。
4. do_yield 设置 need_resched。主动让出与时钟中断在 trap() 返回用户态时
   共用同一个调度检查点。
5. do_kill 设置 PF_EXITING。spin 中持续运行的子进程会因时钟中断进入内核，
   trap() 返回 U 态前检查标志并处理退出。可中断等待的目标会被唤醒，
   例如 do_wait() 恢复后也会检查 PF_EXITING。
6. 我不确定目标已经 PF_EXITING 时，do_kill 应返回 -E_KILLED 还是 0；
   spin 只 kill 一次，看不出区别。请按现有错误码语义给出判断。
7. 我认为 idleproc 和 initproc 不允许退出，必须 panic，因为 cpu_idle 和
   init_main 依赖它们存在。

**请核对** 分别推演父进程先 wait、子进程先 exit 的状态及唤醒顺序，结合 exit、spin、yield 说明测试能验证的结论。

[RELY]
// 宏与常量（kern/process/proc.h、kern/mm/memlayout.h、libs/error.h）
PROC_UNINIT/PROC_SLEEPING/PROC_RUNNABLE/PROC_ZOMBIE
PF_EXITING 0x00000001
WT_CHILD (0x00000001 | WT_INTERRUPTED)、WT_INTERRUPTED 0x80000000
KSTACKPAGE 2、KSTACKSIZE 2*PGSIZE
MAX_PROCESS 4096、MAX_PID 8192
E_INVAL 3、E_BAD_PROC 2、E_KILLED 9、E_NO_MEM 4

// 数据结构（kern/process/proc.h、kern/mm/vmm.h）
struct proc_struct { ... state、pid、kstack、need_resched、parent、mm、
  context、tf、pgdir、flags、name、list_link、hash_link、exit_code、
  wait_state、cptr/yptr/optr ... };
struct mm_struct { ... mmap_list、mmap_cache、pgdir、map_count、mm_count ... };

// 可用的全局变量与函数
current、idleproc、initproc、boot_pgdir_pa
schedule、wakeup_proc、do_wait、do_fork、put_kstack、kfree
lsatp、flush_tlb、mm_count、mm_count_dec、put_mm、put_pgdir、mm_destroy、
unmap_range、exit_range
unhash_proc、remove_links、find_proc、set_links
local_intr_save、local_intr_restore、trap_in_kernel

[GUARANTEE]
核对涉及的接口
```c
int do_exit(int error_code);   // kern/process/proc.c
int do_yield(void);
int do_kill(int pid);
```

逐条输出文字判断、源码位置、边界条件与可用于验证的测试。

[SPECIFICATION]

## do_exit
**Pre-Condition**:
- current 指向当前执行的进程。

**Post-Condition**:
- current 的用户 mm 已释放（引用计数归零时）；state=PROC_ZOMBIE，
  exit_code 已保存；父进程或 initproc 按等待状态被唤醒；当前进程不再返回，
  由调度器接管。

**Case 1**（current 是 idleproc 或 initproc）：panic，不允许退出。
**Case 2**（current->mm == NULL）：跳过地址空间处理，保存退出码并进入
  僵尸状态，后续的唤醒和过继逻辑不变。
**Case 3**（有用户 mm）：切回启动页表、刷新 TLB、引用计数减一，归零时释放
  mm 和页目录。
**Case 4**（父进程在 WT_CHILD 上等待）：唤醒父进程。
**Case 5**（存在子进程）：把子进程过继给 initproc；若子进程已是僵尸且
  initproc 在等待，唤醒 initproc。
**Case 6**（收尾）：调用 schedule，正常情况下不再返回。

**Requirements**:
- 退出路径不能释放自己的内核栈和 PCB。
- 唤醒和过继必须关中断完成。
- 释放 mm 前必须离开当前页表。

## do_yield
**Pre-Condition**:
- current 有效。

**Post-Condition**:
- current->need_resched 置 1，返回 0；不直接切换上下文。

**Case 1**（正常调用）：设置重调度标志，返回 0。

**Requirements**:
- 由 trap() 在返回用户态前统一调用 schedule()。

## do_kill
**Pre-Condition**:
- pid 为任意整数。

**Post-Condition**:
- 找到目标且尚未设置 PF_EXITING：置标志，必要时唤醒，返回 0；目标已经设置
  PF_EXITING：返回 -E_KILLED；找不到目标：返回 -E_INVAL。

**Case 1**（目标存在且未设置 PF_EXITING）：设置退出标志；若目标在可中断等待，
  立即唤醒。
**Case 2**（目标已经 PF_EXITING）：返回 -E_KILLED，不重复处理。
**Case 3**（pid 非法或不存在）：返回 -E_INVAL。

**Requirements**:
- 只设置标志，不直接释放目标进程的资源。
- 唤醒条件必须与 wait_state 的语义一致。
~~~

#### 实现迭代与验证

资源回收分两个阶段。子进程先释放对地址空间的引用，并保留退出状态供父进程读取。父进程在 `wait` 中完成内核栈和 PCB 的回收，避免子进程在仍使用内核栈时释放它。`init_main()` 在等待结束后核对进程数、父子链、空闲页及内核分配计数。 [用户进程退出测试](../code/user/exit.c)

### 4.5 提示词设计与迭代

#### 4.5.1 Spec 与提示词的写法

课程提示词采用 `[PROMPT]`、`[RELY]`、`[GUARANTEE]`、`[SPECIFICATION]` 四段。先在 `[PROMPT]` 写出读代码后得到的推导与疑问，在 `[RELY]` 列出所依据的接口和常量，在 `[GUARANTEE]` 约定文字核对的结果，再用 `[SPECIFICATION]` 记录接口的前置条件、预期行为和边界。 [提示词结构](http://oslab.mobisys.top/lab2026/_book/lab0.5/3_prompt_structure.html) · [提示词工程](http://oslab.mobisys.top/lab2026/_book/lab0.5/2_prompt_engineering.html)

以模块一为例，根据用户库确认 `a0` 和 `a1–a5` 的传参约定，再根据 `copy_thread()` 复制整个 Trap 帧的行为，推导 `epc` 需要在分派之前前移。AI 核对时列出源码依据和可用的验证方式。`test_lab5_syscall()` 断言 `epc` 的最终值，子进程能否继续执行还可结合 `forktest` 的输出检查。

| 模块 | 推导时的关注点 | 核对依据 |
| --- | --- | --- |
| 一 | 返回地址前移、调用号分派、返回值回填 | `test_lab5_syscall()` 检查 `epc`、`getpid` 和非法调用号 0 |
| 二 | 用户态入口、栈和 BSS 清零 | `hello` 检查用户程序运行，`testbss` 检查零初始化及读写 |
| 三 | 普通 fork 的页映射和父子返回值、批量回收 | 物理页独立性由源码核对，`forktest` 与 `exit` 验证父子执行和回收 |
| 四 | 退出码、等待参数、进程终止和主动让出 | `exit`、`badarg`、`spin` 和 `yield` |

#### 4.5.2 各成员的提示词

| 成员 | AI 工具 | 提示词 | 覆盖的接口 | 定稿位置 |
| --- | --- | --- | --- | --- |
| 2414004-王乐 | Cursor / 豆包 | 用户态系统调用 | `exception_handler`、`syscall`、9 个 `sys_*`、`SAVE_ALL`/`RESTORE_ALL` | 功能模块一 |
| 2414004-王乐 | Cursor / 豆包 | 退出、让出与终止 | `do_exit`、`do_yield`、`do_kill` | 功能模块四 |
| 2413994-陈宇凡 | Cursor / Claude Opus 5.5 | 创建与加载第一个用户进程 | `alloc_proc`、`kernel_thread`、`init_main`、`user_main`、`kernel_execve`、`do_execve`、`load_icode`、`do_wait` | 功能模块二 |
| 2413994-陈宇凡 | Cursor / Claude Opus 5.5 | 复制用户进程 | `do_fork`、`copy_mm`、`dup_mmap`、`copy_range` | 功能模块三 |
| 2411820-刘家文 | codex / gpt-6 | 源码对照与报告核对（只读） | 96 个文件的差异清单、`grade.sh` 的 13 个用例、报告中的数字和链接 | 4.5.4 节 |

#### 4.5.3 设计边界与验证记录

| 模块 | 推演中发现的风险 | 源码处理与验证依据 |
| --- | --- | --- |
| 一 | 如果 `fork` 复制的 Trap 帧仍指向原 `ecall`，子进程可能再次发起调用 | `exception_handler()` 在分派前推进 `epc`。注入测试检查最终 `epc`，`forktest` 检查子进程可继续执行。 [异常处理](../code/kern/trap/trap.c) · [注入测试](../code/tools/test_lab5.c) |
| 一 | 调用号在范围内，但分发表项为空 | 源码检查范围和表项。注入测试使用非法编号 0，`SYS_clone` 空槽的行为由源码核对。 [系统调用分派](../code/kern/syscall/syscall.c) |
| 一 | 从 U 态再次陷入时需要切到内核栈 | 返回 U 态前设置 `sscratch`。`yield` 的多次往返为这条路径提供运行证据。 [Trap 入口和返回](../code/kern/trap/trapentry.S) |
| 二 | ELF 段的文件部分与清零部分可能跨页 | `load_icode()` 按页计算偏移和长度。`hello` 确认用户程序能运行，`testbss` 检查 BSS 的零初始化和读写。 [装载实现](../code/kern/process/proc.c) · [BSS 测试](../code/user/testbss.c) |
| 二 | 无效 PID 或不可写的退出码地址造成错误回收 | `do_wait()` 校验地址及子进程关系。`badarg` 检查无效 PID、非法指针和正常回收。 [参数测试](../code/user/badarg.c) |
| 三 | 复制部分页面后，下一页分配或插入失败 | `copy_range()` 在插入失败时释放尚未映射的新页，`copy_mm()` 负责清理已建立的映射。失败分支通过源码核对，`forktest` 验证批量创建与回收。 [页复制](../code/kern/mm/pmm.c) · [批量创建测试](../code/user/forktest.c) |
| 四 | 在退出进程仍使用自身资源时过早释放页表或内核栈 | `do_exit()` 先切到启动页表，父进程通过 `wait` 回收子进程内核栈和 PCB。`exit` 检查退出码与重复等待，`spin` 检查终止及回收。 [进程控制](../code/kern/process/proc.c) · [退出测试](../code/user/exit.c) |

本机复核中实际遇到的问题是 GCC 14.2.0 报告整数到指针转换错误。调整临时副本的诊断选项后通过编译，QEMU 运行仍停在 OpenSBI 交接，具体记录见第五节。

#### 4.5.4 汇总与核对提示词

2411820-刘家文不直接改内核代码，负责把报告里的说法和代码、评分脚本对齐。这个提示词要求 AI 做只读核对，不允许改代码，也不允许生成实现。

~~~text
[PROMPT]
**任务**：只读核对，不修改任何源码。对照课程原始 lab5_new 与本仓库 code/，
产出一份差异清单；再逐条核对报告中的数字、函数名、分组和结论是否与
code/、tools/grade.sh 和 make grade 截图一致。

**我的思考（请先核对，再给结论）**：
1. 原始包与本仓库各有 96 个文件。我预期差异集中在物理内存、虚拟内存、
   进程管理、Trap、系统调用以及构建/评分脚本，但具体文件数不能凭印象，
   要用哈希或 diff 判定。
2. 报告写了 13 个用例、130/130。我数过 grade.sh 的 run_test 正好 13 个；
   每个用例由 default_check 的 7 分行为检查和 3 分公共输出检查组成，
   所以总分是 13×10=130。请复核这个推算，并指出哪些检查属于“公共检查”。
3. 报告说“11 个文件内容不同”。请用逐文件比较复核，并说明这些文件中哪些
   是 lab5 必做、哪些是前序实验继承、哪些是构建适配。
4. 报告把 do_wait 放在模块二、copy_mm 放在模块三，与练习原文的函数分组
   一致；请核对报告正文的函数名、参数和分组有没有写错。
5. 报告正文的链接指向 ../code/... 和 ../images/...。请检查每个目标是否
   存在，链接文字与目标是否对应。

**操作要求**：不要修改代码，不要生成实现，不要重新运行 make grade（截图
已由小组提供）。只输出清单、结论和证据（文件路径与行号）。发现报告与代码
不一致时，指出哪一侧需要改，并给出建议表述。

**输出要求**：一张差异表、一张“报告说法/证据/结论”表、一份需要修正的
句子列表。

[RELY]
- 课程原始包：lab5_new（96 个文件）
- 本仓库：code/（96 个文件）
- 报告：report/report.md
- 评分脚本：code/tools/grade.sh（run_test 13 次，default_check 为 7+3 分）
- 注入测试：code/tools/test_lab5.c、code/tools/inject.py
- 截图：images/lab5-make-grade.png
- 标记：kern/ 下各文件中的 //lab5 functionN YOUR CODE 与 //lab2/3/4 注释

[GUARANTEE]
产出三份结果，不产出任何 C 代码：
1. 差异表：文件、原始/本地、差异摘要、是否属于 lab5 必做。
2. 核对表：报告中的数字、函数名、分组、链接 → 证据 → 一致/不一致。
3. 问题列表：位置、问题、建议改法。

[SPECIFICATION]

## 差异核对
**Pre-Condition**:
- 两个源码树可读；本地 code/ 未被修改。
**Post-Condition**:
- 每个文件都有“相同/不同/仅一侧存在”的结论；不同文件给出差异摘要。
**Case 1**（仅注释或格式差异）：标为“非功能差异”。
**Case 2**（实现差异）：标为“功能差异”，指出涉及的函数。
**Case 3**（构建或评分脚本差异）：单独列出，说明是否影响 make grade。
**Case 4**（仅一侧存在）：说明缺失一侧及影响。
**Requirements**: 用文件哈希或 diff 判定，不凭函数名猜测。

## 报告一致性核对
**Pre-Condition**:
- report/report.md 可读，且与提交版本一致。
**Post-Condition**:
- 报告中每个可核对的数字、函数名、测试名和链接都有证据与结论。
**Case 1**（一致）：记录证据位置。
**Case 2**（数字不符）：给出正确数字和计算方式。
**Case 3**（函数名或分组不符）：给出练习原文和代码中的实际归属。
**Case 4**（链接失效）：给出实际路径或建议删除。
**Case 5**（结论与代码行为不符）：指出代码依据，建议改写。
**Requirements**: 不修改报告正文，只列问题。
~~~

#### 4.5.5 提示词自查

每段提示词都明确写出自己的判断、代码依据和需要确认的问题。AI 的交付是文字核对，说明结论、反例和可用于验证的测试。规格中的预期行为与实际验证结果分别用源码和运行记录支撑。

## 五、测试与验证

在源码目录可使用 `make qemu` 启动默认用户程序，用 `make grade` 按用例构建和运行评分。提交的截图来自 `make grade`，其中 13 个用例各为 10 分，每项的程序结果检查和公共输出检查均通过，合计 **130/130**。公共检查包括内存初始化、自检输出以及注入的进程创建、系统调用和进程控制测试。 [评分脚本](../code/tools/grade.sh) · [注入测试](../code/tools/test_lab5.c)

| 场景 | 截图中的用例 | 结果 |
| --- | --- | --- |
| 课程兼容用例 | `badsegment`、`divzero`、`softint` | 3 项通过 |
| 非法地址读取 | `faultread`、`faultreadkernel` | 2 项通过 |
| 用户程序装载和地址空间 | `hello`、`testbss`、`pgdir` | 3 项通过 |
| 调度和参数检查 | `yield`、`badarg` | 2 项通过 |
| 退出、终止和进程复制 | `exit`、`spin`、`forktest` | 3 项通过 |

![Lab5 make grade 自动评分，13 个用例通过，总分 130/130](../images/lab5-make-grade.png)

截图开头的 `testbss.c:29` 数组越界警告对应测试程序主动进行的越界写入。该用例先检查 BSS 零初始化和正常读写，随后执行越界测试，截图中它的两项检查均为 `OK`。 [testbss 源码](../code/user/testbss.c)

**本机复核记录。** 使用当前机器的 WSL 和临时源码副本复核时，RISC-V GCC 14.2.0 在 [kmalloc.c](../code/kern/mm/kmalloc.c) 的 `kva2page(kva)` 处报告整数到指针的类型转换错误。在临时副本中将该警告降级并选择 `gdb-multiarch` 后，编译通过，QEMU 10.2.1 的串口输出停在 OpenSBI 交接阶段，本机未复现评分。上图的 130/130 来自小组提供的演示截图。

## 六、实验总结与收获

### 对操作系统的理解

| 操作系统知识点 | 在本实验中的体现 |
| --- | --- |
| 处理器特权级与系统调用 | U 态程序通过 `ecall` 请求服务，内核校验后分派。Trap 帧保存进入内核时的现场及用户态继续执行所需的地址 |
| 进程与程序 | ELF 描述待运行的程序。进程还需要 PCB、内核栈、用户地址空间和寄存器现场。`exec` 在原 PID 上替换映像 |
| 虚拟内存与隔离 | VMA 描述地址范围和访问约束，Sv39 页表记录实际映射与权限。`faultreadkernel` 检查用户进程非法读取内核地址的处理 |
| 调度与上下文 | `switch_to` 保存内核调度现场，Trap 返回恢复完整的用户现场。时钟中断提出重调度请求，返回 U 态前处理该请求 |
| 进程生命周期 | `fork` 创建子进程，`exit` 记录退出状态，`wait` 负责最后回收。僵尸态保留父进程还要读取的退出信息 |

与本章主题相邻的 OS 机制还包括从文件系统装载可执行文件、按需分页与页面置换、多核调度及进程间通信。本实验使用固定的内嵌 ELF、简化调度和立即复制机制，便于验证进程管理的控制流与资源变化。

### AI 协作开发的经验

整理报告时，用课程原始框架和最终代码逐文件对照，能区分实验必做改动、前序实验继承和构建适配（核对提示词见 4.5.4 节）。先把自己推导的执行顺序和预期结果写清楚，再请 AI 检查判断及遗漏的边界。例如，系统调用模块先推演 `epc` 更新与 `fork` 复制现场的先后关系，进程复制模块先判断一页分配失败后由谁清理。最后结合源码和测试现象核对反馈。第四节的四段式提示词保留了阅读源码后的判断和问题。4.5.3 节给出了可通过源码核对的边界及现有测试的验证范围。 

