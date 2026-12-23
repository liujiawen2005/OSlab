# 操作系统实验报告

## 实验基本信息

| 项目 | 内容 |
| --- | --- |
| **实验名称** | Lab6：进程调度（Round Robin 与 Stride Scheduling） |
| **小组成员** | 2411820-刘家文，2414004-王乐，2413994-陈宇凡 |
| **完成日期** | 2026-12-23 |
| **代码分支** | [OSlab / lab6](https://github.com/liujiawen2005/OSlab/tree/lab6) |
| **代码目录** | [lab6/code](https://github.com/liujiawen2005/OSlab/tree/lab6/code) |
| **演示评分** | `make grade`：`[Test RR Scheduler] PASS`、`[Test Stride Scheduler] PASS`、`check output` 全部 `OK`，**Total Score: 60/60** |

### 小组分工

| 成员 | 负责的练习 / 模块 |
| --- | --- |
| 2411820-刘家文 | 功能模块一：`alloc_proc()` 更新、时钟中断更新、调度器框架理解与调度主流程、报告汇总 |
| 2414004-王乐 | 功能模块二：Round Robin 调度算法设计、实现与对比测试 |
| 2413994-陈宇凡 | 功能模块三：Stride Scheduling 调度算法、斜堆优先队列与溢出处理、测试验证 |

### AI 工具使用情况

| 成员 | AI 编程工具 | 底层模型 | 备注 |
| --- | --- | --- | --- |
| 2411820-刘家文 | codex | gpt6.3 | 负责核对框架接口与最终代码 |
| 2414004-王乐 | Cursor | Claude | 负责 RR 模块与对比实验 |
| 2413994-陈宇凡 | Cursor | Claude Opus 5.5 | 负责 Stride 模块与优先级实验 |

---

## 一、实验目的

1. 理解操作系统的调度管理机制，掌握 ucore 调度器框架中“机制与策略分离”的设计思想；
2. 熟悉 `struct sched_class`、`struct run_queue` 以及 `schedule()` 的通用调度流程；
3. 实现缺省的 Round-Robin（时间片轮转）调度算法，并通过 `make grade` 中的 `[Test RR Scheduler]` 测试；
4. 基于调度器框架实现 Stride Scheduling 调度算法，理解步长、优先级、斜堆优先队列以及无符号整数溢出下的比较方法；
5. 通过 `priority` 等用户程序观察不同调度算法下的 CPU 时间分配现象，并定量比较 RR 与 Stride 的差异。

---

## 二、实验环境

| 项目 | 内容 |
| --- | --- |
| 目标架构 | RV64，Sv39 分页，内核虚拟基址 `0xFFFFFFFFC0200000`，物理装载地址 `0x80200000` |
| 交叉工具链 | `riscv64-unknown-elf-gcc` 10.2.0（WSL 复核使用 13.2.0）、GNU Make、Python 3 |
| 模拟平台 | `qemu-system-riscv64` 6.2.0（WSL 复核使用 8.2.2），`-machine virt`，128MB RAM，OpenSBI `fw_dynamic` |
| 评分方式 | `make grade`：复制源码到临时目录，注入 `tools/test_lab6.c`，构建 `priority` 用例并运行 `tools/grade.sh` |

**本机环境适配说明。** 课程原始 Lab6 骨架的 `Makefile` 和 `tools/grade.sh` 使用 `-device loader,file=bin/ucore.img,addr=0x80200000` 装载内核。本机 QEMU 6.2 的 `-bios default` 在仅使用 loader 时把 OpenSBI 的下一跳地址设为 0，内核不会启动；沿用 Lab5 分支的做法改为 `-kernel bin/ucore.img` 后 OpenSBI 能正确跳转到 `0x80200000`。另外本机未安装 `riscv64-unknown-elf-gdb`，因此评分脚本中 `run_qemu()` 在无 GDB 时改为 `wait $pid` 等待 QEMU 运行到 `initproc exit.` 自动退出，并把 `default_timeout` 调整为 120 秒以适应单核 TCG 模拟。

**QEMU 8.2 / OpenSBI 1.3 兼容性修复。** 在 WSL Ubuntu 24.04（QEMU 8.2.2、OpenSBI v1.3、`riscv64-unknown-elf-gcc` 13.2.0）复核时，内核在打印任何信息前就卡住，`-d int` 显示 `exec_page_fault epc=0x8020003c`：写入 `satp` 后立即在物理 PC 取指，而原启动页表只映射了高虚拟地址。为此在 `kern/init/entry.S` 的 `boot_page_table_sv39` 中增加第 2 项（`0x80000000` 的 1GB 身份映射）。启动后又在 `check_boot_pgdir()` 的 `strcpy((void *)0x100, ...)` 处出现 `store_page_fault`：QEMU 8.2 按 Sv39 规范检查非叶 PTE 的保留位，而 `get_pte()` 原本给非叶 PTE 设置了 `PTE_U`。修改 `kern/mm/pmm.c`：`get_pte()` 创建非叶 PTE 只使用 `PTE_V`，`check_pgdir()` 对应断言改为检查 `PTE_V && !PTE_U`；同时在 `page_insert()` 创建叶子 PTE 时显式置 `PTE_A | PTE_D`，避免 Svade 语义下的 Accessed/Dirty 缺位置位异常。上述修复在 QEMU 6.2 与 8.2 上均通过 `make grade` 60/60。

---

## 三、实验整体逻辑分析

### 3.1 本章节的逻辑主线

Lab2～Lab5 已经完成了物理内存管理、虚拟内存管理、内核线程与用户进程。但在 Lab5 中，调度器还是在 `sched.c` 的 `schedule()` 里直接扫描 `proc_list`，从 `current` 之后循环找下一个 `PROC_RUNNABLE` 进程，调度策略与调度框架混在一起。

Lab6 把调度器拆成两层：`kern/schedule/sched.c` 只保留通用调度框架和调度点，具体的入队、出队、选进程、处理时间片等策略全部交给 `struct sched_class` 的函数指针。进程控制块新增 `rq`、`run_link`、`time_slice`、`lab6_run_pool`、`lab6_stride`、`lab6_priority` 六个字段；时钟中断不再直接写 `need_resched = 1`，而是调用统一的 `sched_class_proc_tick(current)`，由当前调度类决定如何消耗时间片。在这个框架下分别实现链表方式的 RR 调度器和斜堆方式的 Stride 调度器，最后在 `sched_init()` 中把当前调度类切换为 `stride_sched_class`。

整体调用关系可以概括为：

```text
kern_init()
  └─ sched_init()               选择调度类，初始化全局 run_queue
       ├─ sched_class = &stride_sched_class
       ├─ rq->max_time_slice = MAX_TIME_SLICE(5)
       └─ sched_class->init(rq)  初始化 run_list / lab6_run_pool / proc_num
  └─ proc_init()                创建 idleproc 与 initproc
       └─ wakeup_proc(initproc)  → sched_class_enqueue(initproc)
  └─ cpu_idle() → schedule()    调度主循环
       ├─ enqueue(current)       当前仍可运行则放回运行队列
       ├─ pick_next()            调度类选出下一个进程
       ├─ dequeue(next)          从运行队列摘除
       └─ proc_run(next)         switch_to 切换上下文
```

### 3.2 功能的逐步实现

1. **补回前序实验代码**：从 Lab5 分支迁移 `default_pmm.c`、`pmm.c`、`vmm.c`、`proc.c`、`switch.S`、`trap.c`、`trapentry.S`、`syscall.c` 中 Lab2～Lab5 的实现，使物理内存、页表、进程创建/退出/等待、用户态 Trap 返回等基础功能在 Lab6 骨架上可编译可运行。
2. **更新进程控制块初始化**：在 `alloc_proc()` 中初始化调度相关字段，保证新进程入队前 `run_link` 是自环链表、`lab6_run_pool` 是空斜堆节点、`time_slice/stride/priority` 有确定初值。
3. **更新时钟中断**：`interrupt_handler()` 的 `IRQ_S_TIMER` 分支设置下一次时钟事件、递增 `ticks`，并调用 `sched_class_proc_tick(current)`。
4. **实现通用调度主流程**：在 `sched.c` 的 `schedule()` 中通过 `sched_class_enqueue / pick_next / dequeue / proc_run` 完成一次调度。
5. **实现 RR 调度**：用双向循环链表维护就绪队列，入队放到队尾，`pick_next` 取队首，`proc_tick` 扣减时间片并在耗尽时置 `need_resched`。
6. **实现 Stride 调度**：用斜堆优先队列按 `lab6_stride` 取最小者，出队/入队用 `skew_heap_remove/insert`，选进程后累加 `BIG_STRIDE / lab6_priority`。
7. **切换调度类并验证**：在 `sched_init()` 中选择 `stride_sched_class`，运行 `make grade` 的单元测试与 `priority` 程序观察 CPU 时间比例。

### 3.3 与课程原始源码的对比

将课程下发的 `lab6_new` 骨架与最终提交的 `code/` 逐文件对照，主要改动如下：

| 改动文件 | 与原始骨架的主要差异 |
| --- | --- |
| `kern/init/entry.S` | 启动页表增加 `0x80000000` 身份映射，兼容 QEMU 8.x / OpenSBI 1.3 写 `satp` 后的首次取指 |
| `kern/mm/default_pmm.c`、`kern/mm/pmm.c`、`kern/mm/vmm.c` | 补回 Lab2 物理页管理、Lab4/5 的 `page_remove/page_insert/copy_range/print_pgdir/dup_mmap` 等前序实验代码；`get_pte()` 非叶 PTE 去掉保留的 `PTE_U`，`page_insert()` 叶子 PTE 增加 `PTE_A/PTE_D`，兼容 QEMU 8.2 |
| `kern/process/proc.c` | 补回 Lab4/5 进程管理代码；在 `alloc_proc()` 中增加 Lab6 的六个调度字段初始化；保留 `lab6_set_priority()` |
| `kern/process/switch.S`、`kern/trap/trapentry.S` | 补回 Lab4 上下文切换寄存器保存/恢复与 Lab3/5 的 `SAVE_ALL/RESTORE_ALL`、Trap 入口返回 |
| `kern/trap/trap.c` | 补回 Lab3/5 的 `interrupt_handler()` 与 `exception_handler()`；时钟分支改为 `sched_class_proc_tick(current)`；去掉 `print_ticks()` 中 `DEBUG_GRADE` 提前 `panic("EOT")` 的代码 |
| `kern/syscall/syscall.c` | 补回 Lab5 的系统调用处理函数与 `syscall()` 分发，并把 `syscall()` 放到 `syscalls[]`/`NUM_SYSCALLS` 定义之后；保留 `sys_gettime()` 与 `sys_lab6_set_priority()` |
| `kern/schedule/sched.c` | 保留 Lab6 调度框架；实现 `schedule()`；`sched_init()` 切换为 `stride_sched_class` |
| `kern/schedule/default_sched.c` | 从空模板补齐 `RR_init/RR_enqueue/RR_dequeue/RR_pick_next/RR_proc_tick` 和 `default_sched_class` |
| `kern/schedule/default_sched_stride.c` | 从空模板补齐步长比较函数、Stride 五个接口和 `stride_sched_class` |
| `Makefile`、`tools/grade.sh` | 为本机 QEMU/GDB 环境适配内核装载方式与评分等待逻辑（见“实验环境”） |

---

## 四、实验内容与实现

### 功能模块一：调度器框架准备、代码更新与理解

**负责人** 2411820-刘家文。

#### 模块功能描述

- **`alloc_proc()`（`kern/process/proc.c`）**：在保留前序实验 `state/pid/pgdir` 初始化基础上，为新建 PCB 设置调度初始状态：
  - `proc->rq = NULL;`：尚未进入任何运行队列；
  - `list_init(&(proc->run_link));`：让 `run_link` 成为自环空链表节点，RR enqueue 才能通过 `assert(list_empty(&proc->run_link))`；
  - `proc->time_slice = 0;`：入队时由调度器按 `max_time_slice` 赋值；
  - `skew_heap_init(&(proc->lab6_run_pool));`：斜堆节点的 left/right/parent 清空；
  - `proc->lab6_stride = 0;`、`proc->lab6_priority = 0;`：Stride 初值，优先级 0 在 Stride 中按 1 处理。
- **`interrupt_handler()`（`kern/trap/trap.c`）**：`IRQ_S_TIMER` 分支继续调用 `clock_set_next_event(); ticks++;`，把原来 Lab5 直接写 `current->need_resched = 1` 改为：
  ```c
  if (current != NULL)
  {
      sched_class_proc_tick(current);
  }
  ```
  其余软中断、外部中断、未知中断分支保持不变。
- **`schedule()`（`kern/schedule/sched.c`）**：通用调度主流程：
  ```c
  void schedule(void)
  {
      bool intr_flag;
      struct proc_struct *next = NULL;
      local_intr_save(intr_flag);
      {
          current->need_resched = 0;
          if (current->state == PROC_RUNNABLE)
              sched_class_enqueue(current);
          if ((next = sched_class_pick_next()) != NULL)
              sched_class_dequeue(next);
          if (next == NULL)
              next = idleproc;
          next->runs++;
          if (next != current)
              proc_run(next);
      }
      local_intr_restore(intr_flag);
  }
  ```
  其中 `sched_class_enqueue()` 内部会跳过 `idleproc`，`idleproc` 不在任何调度类的队列里。

#### 任务一 Spec 与 Prompt（alloc_proc）

**Spec**：修改 `alloc_proc()`，在 `memset` 清零并设置 `state/pid/pgdir` 后，按 `struct proc_struct` 实际字段类型初始化 `rq/run_link/time_slice/lab6_run_pool/lab6_stride/lab6_priority`，不得改变前序实验对其他字段的初始化，也不得提前把进程加入运行队列。

**Prompt**：

```text
请阅读 kern/process/proc.h 中 struct proc_struct 的定义，以及 kern/process/proc.c
中标有 “//lab6 function1-1 YOUR CODE update alloc_proc” 的位置，在保留 lab4/lab5
已有 alloc_proc 初始化（kmalloc、memset、state=PROC_UNINIT、pid=-1、pgdir=boot_pgdir_pa）
的基础上，补充 Lab6 调度相关字段初始化：
1. rq = NULL；
2. 使用 list_init(&proc->run_link) 初始化运行队列链表节点；
3. time_slice = 0；
4. 使用 skew_heap_init(&proc->lab6_run_pool) 初始化斜堆节点；
5. lab6_stride = 0；
6. lab6_priority = 0。
要求：不得删除或改写前序实验对其他 PCB 字段的初始化；不要在这里调用 enqueue 或把进程加入任何队列；
只修改 alloc_proc 函数内部，保持原有注释和代码风格，确保编译通过。
```

#### 任务二 Spec 与 Prompt（interrupt_handler）

**Spec**：`IRQ_S_TIMER` 分支必须重新设置下一次时钟事件、递增 `ticks`，并通过 `sched_class_proc_tick(current)` 把节拍交给当前调度类；不能删除其他中断分支，也不能在中断处理中写死 RR/Stride 逻辑。

**Prompt**：

```text
请阅读 kern/trap/trap.c 中 interrupt_handler() 的现有实现和 kern/schedule/sched.h 中
sched_class_proc_tick(struct proc_struct *proc) 的声明，在 “//lab6 function1-2 YOUR CODE
update interrupt_handler” 标记处完成 Lab6 更新：
1. IRQ_S_TIMER 分支保留 clock_set_next_event() 与 ticks++；
2. 当 current != NULL 时调用 sched_class_proc_tick(current)，删除原来直接设置
   current->need_resched = 1 的写法；
3. 保留 IRQ_S_SOFT、IRQ_S_EXT、default 分支及其他异常处理逻辑不变；
4. 保持每 100 个 tick 打印一次的输出（但不要因为 DEBUG_GRADE 提前 panic 导致
   priority 用例无法运行完）。
只返回修改后的函数代码并说明原因。
```

#### 任务三：理解调度器框架（分析题）

**（1）`struct sched_class` 各函数指针的作用与调用时机**

| 成员 | 作用 | 调用时机 |
| --- | --- | --- |
| `name` | 调度类名称字符串 | `sched_init()` 打印 `sched class: %s`，也用于测试核对类名 |
| `init(rq)` | 初始化运行队列内部结构（链表/斜堆/计数） | `sched_init()` 绑定 `sched_class`、设置 `max_time_slice` 后调用 |
| `enqueue(rq, proc)` | 把可运行进程放入运行队列，重置/维护时间片与 `rq` 指针 | `wakeup_proc()` 唤醒非当前进程时、`schedule()` 把仍可运行的 current 放回队列时 |
| `dequeue(rq, proc)` | 把进程从运行队列移除，更新 `proc_num` 等状态 | `schedule()` 通过 `pick_next()` 选中 next 后立即调用 |
| `pick_next(rq)` | 按策略选择下一个运行进程，队列空返回 `NULL` | `schedule()` 选择下一进程时 |
| `proc_tick(rq, proc)` | 处理一次时钟节拍：扣减 `time_slice`，耗尽时置 `need_resched = 1` | `interrupt_handler()` 的 `IRQ_S_TIMER` 通过 `sched_class_proc_tick(current)` 调用 |

使用函数指针而不是写死固定函数，是为了把“什么时候调度”（框架：`schedule()`、`wakeup_proc()`、时钟中断）与“怎么选进程”（策略：RR/Stride）解耦。新增调度算法只需实现同一套接口并用 `struct sched_class` 注册，不必修改 `sched.c` 的调度流程；同时可以在 C 语言中模拟面向对象的多态，便于按课程要求切换算法和开展单元测试。

**（2）`lab5` 与 `lab6` 中 `struct run_queue` 的差异及原因**

Lab5 的简单轮转调度没有独立的 `run_queue` 抽象，`schedule()` 直接遍历全局 `proc_list` 找 `PROC_RUNNABLE` 进程。Lab6 引入了由调度类管理的 `struct run_queue`，包含：
- `run_list`：双向循环链表头，供 RR 调度器组织就绪队列；
- `proc_num`：队列中的进程数量；
- `max_time_slice`：单个进程一次入队可运行的最大时间片；
- `lab6_run_pool`：斜堆优先队列根指针，仅供 Stride 调度器使用。

Lab6 同时支持链表和斜堆两种组织方式，是因为 RR 只需要 O(1) 的 FIFO 入队/取队首，而 Stride 需要在 O(log n) 时间内找到最小 `stride` 的进程；把两种结构放在同一个 `run_queue` 中，调度框架就能用同一套 `struct sched_class` 接口管理不同策略，具体调度类只使用自己需要的字段（RR 使用 `run_list`，Stride 使用 `lab6_run_pool`），互不干扰。

**（3）`sched_init()`、`wakeup_proc()`、`schedule()` 在 Lab6 中的变化及解耦**

- `sched_init()`：不再只初始化某个具体队列，而是把 `sched_class` 指向选定的调度类（最终为 `&stride_sched_class`），初始化全局 `rq` 的 `max_time_slice`，再通过 `sched_class->init(rq)` 让具体算法初始化自己的结构，最后打印调度类名。
- `wakeup_proc()`：把进程状态从非 `PROC_RUNNABLE` 改为 `PROC_RUNNABLE` 后，若 `proc != current` 则调用 `sched_class_enqueue(proc)`，由当前调度类决定如何入队；Lab5 只是改状态，等待 `schedule()` 扫描 `proc_list`。
- `schedule()`：不再直接遍历 `proc_list`，而是依次调用 `sched_class_enqueue(current)`（若 current 仍可运行）、`sched_class_pick_next()`、`sched_class_dequeue(next)`，最后 `proc_run(next)`。框架完全不关心队列是链表还是斜堆。

**（4）调度类初始化流程**

```text
kern_init()
  → vmm_init()      完成虚拟内存初始化
  → sched_init()
       ├─ list_init(&timer_list)
       ├─ sched_class = &stride_sched_class   （default_sched.h 中 extern 声明，sched.c 包含该头文件）
       ├─ rq = &__rq
       ├─ rq->max_time_slice = MAX_TIME_SLICE (5)
       ├─ sched_class->init(rq)  → stride_init(rq)：run_list 置空、lab6_run_pool=NULL、proc_num=0
       └─ cprintf("sched class: %s\n", sched_class->name)
  → proc_init()
       ├─ alloc_proc() 创建 idleproc（随后 proc_init() 设置 pid=0、state=RUNNABLE、need_resched=1）
       ├─ kernel_thread(init_main...) 创建 initproc，wakeup_proc 将 initproc 入队
  → clock_init() → intr_enable() → cpu_idle() → schedule()
```

`default_sched_class` / `stride_sched_class` 在 `default_sched.c`、`default_sched_stride.c` 中定义为 `struct sched_class` 全局对象，`default_sched.h` 用 `extern` 暴露给 `sched.c`。`sched_init()` 把框架的静态指针 `sched_class` 指向具体对象后，后续所有调度点都通过这个指针间接调用，完成框架与实现的关联。

**（5）完整进程调度流程图与 `need_resched` 的作用**

```text
                  ┌──────────────────────────────┐
                  │        时钟中断到来           │
                  │  interrupt_handler(IRQ_S_TIMER)
                  └──────────────┬───────────────┘
                                 │ clock_set_next_event(); ticks++;
                                 ▼
                  sched_class_proc_tick(current)
                     │ current != idleproc
                     ▼
              current->sched_class->proc_tick(rq, current)
                     │ time_slice--; 若 time_slice==0:
                     ▼
              current->need_resched = 1
                                 │
                                 ▼ (中断返回 / trap 返回路径)
        trap(): 若 !in_kernel && current->need_resched
                                 │
                                 ▼
                          schedule()
        ┌────────────────────────┼─────────────────────────┐
        │ current->need_resched=0                            │
        │ current 状态==RUNNABLE? ──是──► sched_class_enqueue(current)
        │                                                    │
        │ next = sched_class_pick_next(rq)                   │
        │ next != NULL? ──是──► sched_class_dequeue(next)    │
        │ next == NULL? ──是──► next = idleproc              │
        │ next->runs++                                       │
        │ next != current? ──是──► proc_run(next) → switch_to │
        └────────────────────────────────────────────────────┘
```

`need_resched` 是“需要重新调度”的延迟标志：时钟中断只负责在时间片耗尽时把它置 1，并不在中断处理函数内部直接切换进程；时钟中断触发的 `schedule()` 放在 Trap 返回用户态之前（`trap()` 中 `!in_kernel && current->need_resched`）或 `cpu_idle()` 循环中执行；`do_wait()`、`do_exit()` 等阻塞路径也会直接调用 `schedule()`。这样既避免在中断上下文中做复杂上下文切换，又保证用户进程在时间片用完后一定会在下一次返回用户态前被抢占。`idleproc` 没有其他进程可运行时也会设置 `need_resched = 1`，使 `cpu_idle()` 不断调用 `schedule()` 检查新就绪进程。

**（6）调度算法切换机制**

添加 Stride 调度算法时只需：① 在 `default_sched_stride.c` 实现 `stride_init/enqueue/dequeue/pick_next/proc_tick`；② 定义 `struct sched_class stride_sched_class = {...}`；③ 在 `default_sched.h` 中 `extern` 声明；④ 在 `sched_init()` 中把 `sched_class = &stride_sched_class`。框架中 `wakeup_proc()`、`schedule()`、`sched_class_proc_tick()` 均无需修改。这正是框架设计便于切换算法的体现：所有调度点只依赖 `sched_class` 抽象接口，更换算法只是替换一个函数指针表。

---

### 功能模块二：Round Robin 调度算法

**负责人** 2414004-王乐。

#### 模块功能描述

`kern/schedule/default_sched.c` 实现完整的 RR 调度模块：

- `RR_init(rq)`：`list_init(&(rq->run_list))`、`rq->proc_num = 0`，并设置 `rq->max_time_slice = MAX_TIME_SLICE`（评分单测会把局部 `run_queue` 清零后直接调用 `init`，所以 `init` 内也要给出最大时间片）、`rq->lab6_run_pool = NULL`。
- `RR_enqueue(rq, proc)`：断言 `proc->run_link` 当前为空链表节点；用 `list_add_before(&(rq->run_list), &(proc->run_link))` 把进程插到循环链表头之前（即队尾），保证先进先出；若 `time_slice == 0` 或大于 `max_time_slice` 则重置为 `max_time_slice`；设置 `proc->rq = rq`，`rq->proc_num++`。
- `RR_dequeue(rq, proc)`：断言进程在队列中且属于当前 `rq`，`list_del_init(&(proc->run_link))` 摘除并重新自环，`proc->rq = NULL`，`rq->proc_num--`。
- `RR_pick_next(rq)`：取 `list_next(&(rq->run_list))`；若回到表头说明队列为空，返回 `NULL`；否则 `le2proc(le, run_link)` 返回队首进程。
- `RR_proc_tick(rq, proc)`：若 `time_slice > 0` 则减 1；当 `time_slice == 0` 时置 `proc->need_resched = 1`。
- `struct sched_class default_sched_class`：`name = "RR_scheduler"`，五个函数指针分别指向上述函数，供 `sched_init()`（或测试）接入统一框架。

**边界情况处理**：空队列 `pick_next` 返回 `NULL` 后由 `schedule()` 回退到 `idleproc`；`enqueue` 用 `list_empty` 防止同一个进程重复入队破坏链表；`dequeue` 用 `list_del_init` 保证 `run_link` 回到干净自环状态；`time_slice` 无效（0 或超过上限）时在入队阶段重置；`idleproc` 由 `sched_class_enqueue` 在框架层过滤，不进入运行队列。

#### Spec 与 Prompt

**Spec**：在 `kern/schedule/default_sched.c` 的 `//lab6 function2 YOUR CODE` 处实现五个 RR 接口及 `default_sched_class`，类名必须为 `"RR_scheduler"`；通过 `make grade` 的 `[Test RR Scheduler] PASS`，并在 QEMU 中能观察到进程按时间片轮转。

**Prompt**：

```text
请在 kern/schedule/default_sched.c 的 “//lab6 function2 YOUR CODE” 位置，参考 kern/schedule/sched.h
中的 struct sched_class 和 struct run_queue、kern/process/proc.h 中的 struct proc_struct，
实现完整的 Round Robin 调度模块：
1. RR_init：初始化 rq->run_list 双向循环链表，proc_num=0，max_time_slice=MAX_TIME_SLICE，
   lab6_run_pool=NULL；
2. RR_enqueue：断言 proc->run_link 为空，把 proc->run_link 用 list_add_before 插到队列尾部
   （rq->run_list 之前）；若 proc->time_slice==0 或大于 rq->max_time_slice，则设置为
   rq->max_time_slice；设置 proc->rq=rq，rq->proc_num++；
3. RR_dequeue：断言 proc->run_link 非空且 proc->rq==rq，list_del_init 摘除，proc->rq=NULL，
   rq->proc_num--；
4. RR_pick_next：队列空返回 NULL，否则返回 list_next(&rq->run_list) 对应的
   le2proc(le, run_link)；
5. RR_proc_tick：time_slice>0 则减 1；减到 0 时设置 proc->need_resched=1；
6. 定义 struct sched_class default_sched_class，name="RR_scheduler"，各函数指针指向上述函数。
要求只使用 list.h 中已有接口和 assert，注意空队列、重复入队、时间片无效、idleproc 等边界，
保证可编译并通过 make grade 的 [Test RR Scheduler] 测试，并解释关键链表操作。
```

#### 实现迭代与验证

- 评分测试 `[Test RR Scheduler] PASS`：测试先检查 `default_sched_class.name` 为 `"RR_scheduler"`，再用清零的局部 `run_queue` 调用 `init`，核对 `proc_num == 0` 与 `max_time_slice == MAX_TIME_SLICE`；随后入队 mock 进程核对 `proc_num`、`time_slice`、`pick_next`、`proc_tick` 的 `need_resched` 以及 `dequeue` 后的计数。我们在 `RR_init` 中显式补写 `max_time_slice`，否则局部 `run_queue` 被 `memset` 清零后该断言会失败。
- QEMU 观察：使用 `-DTEST=priority` 构建并在 RR 下运行，输出 `sched class: RR_scheduler`，5 个子进程在 2010ms 内累计值都集中在 `664000～684000`，`sched result: 1 1 1 1 1`。这说明 RR 不区分 `lab6_priority`，所有子进程获得几乎相等的 CPU 时间片；与 Stride 下的 `1 1 2 2 3` 形成对比。

#### 与 Lab5 函数实现差异的比较

以 `wakeup_proc()` 为例：

- Lab5：`wakeup_proc()` 只把睡眠/未初始化进程的状态改为 `PROC_RUNNABLE` 并清 `wait_state`，不把进程放入任何队列；因为 Lab5 的 `schedule()` 每次直接遍历全局 `proc_list` 查找可运行进程。
- Lab6：`wakeup_proc()` 在 `proc != current` 时必须调用 `sched_class_enqueue(proc)`，把新唤醒进程交给当前调度类入队（RR 放队尾，Stride 插入斜堆）；`current` 自己继续运行，等 `schedule()` 时再按状态决定是否入队。

为什么必须改：如果 Lab6 仍只改状态而不 `enqueue`，RR 的 `run_list` 里就不会出现刚被 `wakeup_proc()` 唤醒的进程（例如 `do_fork()` 产生的子进程、`do_wait()` 唤醒的父进程），`pick_next()` 只能从旧队列取进程，新进程可能永远得不到调度，甚至队列为空时系统只运行 `idleproc`。同理，若 `interrupt_handler()` 不改为调用 `sched_class_proc_tick(current)` 而直接写 `need_resched = 1`，`time_slice` 永远不会减少，5 tick 的时间片设置失效，系统会退化为每个 tick（10ms）都触发一次调度；RR 仍会轮转，Stride 也仍会按 `stride` 选择进程，只是都不再按设计的时间片粒度运行。把调度状态更新交给调度类接口，正是 Lab6 框架解耦的关键。

#### RR 优缺点与时间片大小的影响

**优点**：实现简单、公平性好，所有就绪进程按到达/入队顺序轮流使用 CPU，不会饥饿；响应时间较可预测，适合分时交互系统；无需预先知道进程运行时间。

**缺点**：不区分优先级，紧急/重要进程和普通进程获得相同时间片；时间片固定时，CPU 密集型进程和 I/O 密集型进程可能不公平（I/O 进程经常在时间片用完前阻塞，醒来又排到队尾）；队列长时等待时间 = 队列长度 × 时间片，交互延迟可能变大；频繁上下文切换有开销。

**时间片大小的影响**：时间片过小 → 上下文切换次数剧增，CPU 有效利用率下降，调度开销占比升高；时间片过大 → 退化为 FIFO，交互进程响应变慢，短作业等待时间变长，时间片轮转的公平性/抢占性体现不出来。一般选为略大于一次典型交互所需时间、同时使切换开销占 CPU 时间不到 1% 的量级。ucore 中 `MAX_TIME_SLICE = 5` 个 tick，10ms 一个 tick，即约 50ms。

#### 拓展思考：带优先级的 RR 与多核

- **支持优先级的 RR**：提示词需要求给 `proc_struct` 增加 `priority` 字段（或复用 `lab6_priority`），把单一 `run_list` 改为多个优先级队列（如多级反馈队列或按优先级分组的链表数组）；`enqueue` 按优先级插入对应队列；`pick_next` 从最高优先级非空队列取队首；`proc_tick` 可按优先级调整时间片；同时加入老化（aging）机制防止低优先级饥饿。`RR_init` 要初始化所有优先级队列，`proc_num` 统计所有队列总数。
- **多核调度**：当前实现不支持多核。`sched_class` 是全局单一指针，`rq` 是唯一全局 `__rq`，没有 per-CPU 运行队列、CPU 亲和性、负载均衡和跨核 IPI 重调度；`current`、`proc_list` 等也未加 per-CPU 锁。若要让提示词生成多核版本，需要求：为每个 hart 分配独立 `run_queue` 和 `current`（按 hartid 索引）；用自旋锁保护每个 rq 和全局进程表；`sched_init()` 按 hart 初始化；增加 `load_balance()` 将繁忙核的就绪进程迁移到空闲核；`proc_run()` 只切换本核 current；需要时发送软中断/IPI 触发其他核 `schedule()`；处理 CPU 亲和性和进程迁移时的锁顺序，避免死锁。

---

### 功能模块三：Stride Scheduling 调度算法

**负责人** 2413994-陈宇凡。

#### 模块功能描述

`kern/schedule/default_sched_stride.c` 实现 Stride 调度：

- `#define BIG_STRIDE ((uint32_t)0x7FFFFFFF)`：定义大常数 `BigStride`，满足 `BigStride ≤ 2^31 - 1`，使任意两进程 `stride` 之差可用 32 位有符号差正确比较符号。
- `proc_stride_comp_f(void *a, void *b)`：`a`、`b` 是 `skew_heap_entry_t *`，通过 `le2proc(a, lab6_run_pool)` 找回 `struct proc_struct *`；计算 `int32_t c = (int32_t)(p->lab6_stride - q->lab6_stride);`，`c < 0` 返回 `-1`（p 更小，斜堆中 p 优先），`c == 0` 返回 0，`c > 0` 返回 1。使用无符号相减再转有符号，处理 `stride` 溢出回绕。
- `stride_init(rq)`：`list_init(&(rq->run_list))`、`rq->lab6_run_pool = NULL`、`rq->proc_num = 0`、`rq->max_time_slice = MAX_TIME_SLICE`。
- `stride_enqueue(rq, proc)`：若 `proc->lab6_priority == 0` 置为 1（防御未调用 `lab6_set_priority` 的进程）；若 `time_slice == 0` 或超过 `max_time_slice` 则重置为 `max_time_slice`；`proc->rq = rq`；`rq->lab6_run_pool = skew_heap_insert(rq->lab6_run_pool, &(proc->lab6_run_pool), proc_stride_comp_f);`；`rq->proc_num++`。
- `stride_dequeue(rq, proc)`：`rq->lab6_run_pool = skew_heap_remove(rq->lab6_run_pool, &(proc->lab6_run_pool), proc_stride_comp_f);`；`proc->rq = NULL`；`rq->proc_num--`。
- `stride_pick_next(rq)`：若 `rq->lab6_run_pool == NULL` 返回 `NULL`；否则 `le2proc(rq->lab6_run_pool, lab6_run_pool)` 得到堆顶（`stride` 最小）进程；若其 `lab6_priority == 0` 置 1；`uint32_t pass = BIG_STRIDE / proc->lab6_priority;`（若整除为 0 则取 1 防死循环）；`proc->lab6_stride += pass;`；返回该进程。
- `stride_proc_tick(rq, proc)`：与 RR 相同，`time_slice > 0` 时减 1，减到 0 置 `need_resched = 1`。
- `struct sched_class stride_sched_class`：`name = "stride_scheduler"`，五个函数指针指向上述接口。

#### Spec 与 Prompt

**Spec**：在 `default_sched_stride.c` 的 `//lab6 function3 YOUR CODE` 处用斜堆实现 Stride，比较函数必须处理无符号 32 位 stride 回绕，优先级为 0 要有保护，空队列 `pick_next` 返回 `NULL`，并定义 `stride_sched_class` 后把 `sched_init()` 的调度类切换为它。评分需通过 `[Test Stride Scheduler] PASS` 且 `priority` 用例的 `sched result` 符合优先级比例。

**Prompt**：

```text
请在 kern/schedule/default_sched_stride.c 的 “//lab6 function3 YOUR CODE” 位置，基于
libs/skew_heap.h 的斜堆优先队列和 kern/schedule/sched.h 的 struct sched_class/run_queue，
实现完整的 Stride Scheduling 模块：
1. 定义 BIG_STRIDE = 0x7FFFFFFF；
2. proc_stride_comp_f(void *a, void *b)：把 a、b 视为 skew_heap_entry_t*，用
   le2proc(ptr, lab6_run_pool) 得到进程，比较 uint32_t stride 时使用
   (int32_t)(p->lab6_stride - q->lab6_stride)，小于返回 -1，等于返回 0，大于返回 1，
   以正确处理无符号溢出回绕；
3. stride_init：初始化 run_list、lab6_run_pool=NULL、proc_num=0、max_time_slice=MAX_TIME_SLICE；
4. stride_enqueue：若 lab6_priority==0 则设为 1；维护 time_slice；设置 proc->rq=rq；
   用 skew_heap_insert 把 &proc->lab6_run_pool 插入，rq->proc_num++；
5. stride_dequeue：用 skew_heap_remove 删除节点，proc->rq=NULL，rq->proc_num--；
   注意不要依赖 proc->run_link 非空（Stride 的节点由斜堆维护）；
6. stride_pick_next：堆空返回 NULL；取堆顶对应进程；把 lab6_stride 增加
   BIG_STRIDE / lab6_priority（priority 为 0 时按 1），返回该进程；
7. stride_proc_tick：time_slice>0 减 1，减到 0 置 need_resched=1；
8. 定义 struct sched_class stride_sched_class，name="stride_scheduler"；
9. 在 kern/schedule/sched.c 的 sched_init() 中把 sched_class 切换为 &stride_sched_class。
要求使用 skew_heap_insert/skew_heap_remove/skew_heap_init/le2proc/assert，处理空队列、
优先级为 0、时间片耗尽等情况，保证 make grade 通过 [Test Stride Scheduler] 且 priority
用例输出 sched result 约为 1 1 2 2 3，并解释步长、优先级与 stride 累加的关系。
```

#### 提示词要点与生成结果分析

提示词明确覆盖了四类要求：① **调度规则**：每次选 `stride` 最小者，被选进程 `stride += BIG_STRIDE / priority`，`time_slice` 以 `max_time_slice` 为上限并在 tick 中递减；② **数据结构**：用 `lab6_run_pool` 作为斜堆节点、`rq->lab6_run_pool` 作为堆根，入队/出队/取最小分别对应 `skew_heap_insert`/`skew_heap_remove`/`le2proc(rq->lab6_run_pool, ...)`，并说明 Stride 不使用 `run_link`；③ **溢出处理**：指出必须用 `(int32_t)(a-b)` 而非直接 `a < b`，并给出 `BIG_STRIDE = 0x7FFFFFFF` 的依据；④ **框架接口**：五个函数签名、结构体注册、`sched_init()` 切换。AI 生成结果满足主要功能要求，但 Stride 模块内没有直接使用 `assert`（只 include 了 `assert.h`），`skew_heap_init()` 也是在 `alloc_proc()` 和 `skew_heap_insert()` 中调用，与提示词的字面要求存在这处细节差异；实际调试中还修正了 `stride_dequeue` 可能误用 `list_empty(&proc->run_link)` 的问题（测试桩里 `run_link` 未初始化为自环，Stride 也不依赖它），以及 `priority == 0` 时除零/步长为 0 的边界。

#### 提问 1：证明 `STRIDE_MAX – STRIDE_MIN <= PASS_MAX`

设某时刻运行队列中所有可运行进程的 `stride` 最小值为 `S_min`、最大值为 `S_max`。初始时所有进程 `stride = 0`，差为 0，结论成立。假设调度前有 `S_max - S_min <= PASS_max`，调度时选中 `stride = S_min` 的进程 P，给它加上其步长 `P.pass ≤ PASS_max`，之后：

- 其他进程的 `stride` 不变，仍落在 `[S_min, S_max]` 内；
- P 的新 `stride` 为 `S_min + P.pass`，位于 `[S_min, S_min + PASS_max]`；
- 因此新的最小值 ≥ 原 `S_min`，新的最大值 ≤ 原 `S_min + PASS_max`（因为原 `S_max ≤ S_min + PASS_max` 且 P 的新值也不超过它）；
- 所以新的 `STRIDE_MAX - STRIDE_MIN ≤ PASS_max`。由归纳法，任意调度步骤后该不等式始终成立。直观上，调度器总在“补偿”掉队者：最小值加上最大步长后也不会超过原来的最大值上界，队列中所有进程的 stride 始终被限制在一个宽度为 `PASS_max` 的窗口内。

#### 提问 2：32 位无符号 `stride` 下 `BIG_STRIDE` 的取值

ucore 中 `lab6_stride` 是 `uint32_t`。由提问 1，任意两进程 `stride` 之差（按模运算理解）不超过 `PASS_max = BIG_STRIDE / min_priority ≤ BIG_STRIDE`。我们通过 `(int32_t)(a - b)` 的符号比较理论大小：当 `0 ≤ a - b ≤ 2^31 - 1` 时差转为正数，正确表示 a > b；当差值发生回绕表示成负数时表示 a < b。为此需要 `BIG_STRIDE ≤ 2^31 - 1`，且 `BIG_STRIDE` 足够大以区分不同优先级的步长。通常取 `BIG_STRIDE = 0x7FFFFFFF`（2^31 - 1）。这样即使两个 stride 一个接近 2^32、一个很小（发生回绕），它们的无符号差模 2^32 后转为 `int32_t`，仍落在 `[-BIG_STRIDE, BIG_STRIDE]` 内，用有符号解释符号正确，不会把 98 与 65535 的大小关系判错（16 位例子同理）。其中优先级 `priority ≥ 1` 保证步长 `BIG_STRIDE / priority` 有效。

#### 为什么 Stride 分配的时间片数目与优先级成正比

每个进程 i 的步长 `pass_i = BIG_STRIDE / priority_i`。Stride 调度每次选择当前 `stride` 最小的进程，并让它前进 `pass_i`。由提问 1，所有可运行进程的 `stride` 始终落在宽度不超过 `max_i pass_i ≤ BIG_STRIDE` 的窗口内。经过足够长时间，假设各进程都被调度了 `k_i` 次，其当前 `stride_i = k_i × pass_i`（初值相同为 0，忽略溢出/回绕，因为比较按理论值进行）。调度器不断把最小的 `stride` 加到与最大值相差不超过一个步长的水平，长期看每个进程的 `stride` 都会围绕同一个不断增长的水平线波动，即 `k_i × BIG_STRIDE / priority_i ≈ S`，所以 `k_i ∝ priority_i`。又因为每个时间片长度相同（`max_time_slice` 个 tick），进程获得的 CPU 时间片数正比于被调度次数 `k_i`，因此 CPU 时间与优先级成正比。优先级越高，`pass` 越小，每次被选中后 `stride` 增长越慢，越容易继续成为最小值，从而获得更多调度机会。

#### 实现迭代与问题记录

1. **`syscall()` 位置导致的编译错误**：把 Lab5 的 `sys_exit` 等函数和 `syscall()` 迁移进 Lab6 `syscall.c` 时，`syscall()` 被放在 `syscalls[]` 与 `NUM_SYSCALLS` 定义之前，编译器报 `NUM_SYSCALLS undeclared`。将 `syscall()` 移到 `syscalls[]` 和 `#define NUM_SYSCALLS` 之后即通过。
2. **`DEBUG_GRADE` 提前结束 `priority`**：骨架的 `print_ticks()` 在 `#ifdef DEBUG_GRADE` 下于第 100 个 tick 打印 `End of Test.` 并 `panic("EOT: kernel seems ok.")`。`make grade` 编译时会加 `-DDEBUG_GRADE`，而 `priority` 需要运行 2000ms（约 200 个 tick），结果在第一个 100 tick 就被 panic 终止，日志缺少 `all user-mode processes have quit.` 和 `init check memory pass.`。删去 `print_ticks()` 中的 `DEBUG_GRADE` 提前 panic 代码（保留每 100 tick 正常打印）后，`priority` 可完整运行。
3. **Stride 测试桩的 `run_link` 未初始化**：`tools/test_lab6.c` 对 mock 进程只做了 `memset` 和 `skew_heap_init(&lab6_run_pool)`，并未 `list_init(&run_link)`。若 `stride_enqueue/dequeue` 中像 RR 一样断言 `list_empty(&proc->run_link)` 会因 `run_link` 未初始化为自环而触发断言失败。Stride 只用斜堆节点，因此移除了对 `run_link` 的依赖。
4. **优先级为 0 的防护**：`alloc_proc()` 中 `lab6_priority` 初值为 0，进程可能在被 `lab6_set_priority()` 设置前就入队/被选中。在 `stride_enqueue()` 和 `stride_pick_next()` 中将 0 视为 1，避免除零和步长为 0 导致 stride 不前进。
5. **本机 QEMU/评分脚本适配**：见“实验环境”说明，`-device loader` 在 QEMU 6.2 下 OpenSBI 不跳转，改为 `-kernel`；评分脚本无 gdb 时无法通过 `-S` 暂停方式控制 QEMU，改为等待 QEMU 自行运行到 initproc exit 退出。

---

## 五、测试与验证

### 5.1 make grade 结果

在源码目录执行 `make grade`，输出如下（完整 60/60）：

```text
$ make grade
lab6 injection complete
priority:                (s)
  -check result:                               -RR Scheduler:                             OK
  -Stride Scheduler:                         OK
OK
  -check output:                             OK
Total Score: 60/60
```

![Lab6 make grade 自动评分，RR/Stride 单元测试与 priority 检查通过，总分 60/60](/images/lab6-make-grade.png)

其中：
- `[Test RR Scheduler] PASS`：验证 `default_sched_class` 的类名、五个接口非空、`RR_init` 清零计数并设置 `MAX_TIME_SLICE`、入队设置时间片、`pick_next` 取队首、`proc_tick` 扣时间片并置 `need_resched`、`dequeue` 计数归零。
- `[Test Stride Scheduler] PASS`：验证 `stride_sched_class` 类名与接口、`stride_init` 的 `lab6_run_pool == NULL`、两进程入堆后 `pick_next` 选最小 stride 的进程并增加其 stride、`proc_tick` 与 `dequeue` 后堆空。
- `check output`：验证启动日志中的 `memory management: default_pmm_manager`、`check_alloc_page() succeeded!`、`check_pgdir() succeeded!`、`check_boot_pgdir() succeeded!`、`kmalloc_init() succeeded!`、`check_vma_struct() succeeded!`、`check_vmm() succeeded.`、`++ setup timer interrupts` 等公共输出；`priority` 用例的 `kernel_execve: pid = 2, name = "priority".`、`set priority to 5..1`、`all user-mode processes have quit.`、`init check memory pass.` 等则由 `default_check()` 中 30 分的 `check_regexps "$@"` 分组检查（对应 `make grade` 输出里 `-check result` 下方的单独 `OK`）。

### 5.2 调度现象对比

在 QEMU 中分别用 RR 与 Stride 运行 `user/priority.c`（5 个子进程分别设置优先级 1～5，运行约 2000ms 并累计 spin_delay 次数）：

| 调度器 | `sched class` | 子进程 acc（pid 3→7） | `sched result` | 结论 |
| --- | --- | --- | --- | --- |
| Round Robin | `RR_scheduler` | 684000, 668000, 664000, 672000, 672000 | `1 1 1 1 1` | 各进程时间片均等，与优先级无关 |
| Stride | `stride_scheduler` | 340000, 504000, 668000, 812000, 1000000 | `1 1 2 2 3` | 优先级越高累计执行越多，大致按优先级比例分配 |

Stride 下完整关键输出：

```text
sched class: stride_scheduler
++ setup timer interrupts
kernel_execve: pid = 2, name = "priority".
set priority to 6
main: fork ok,now need to wait pids.
set priority to 5
set priority to 4
set priority to 3
set priority to 2
set priority to 1
100 ticks
100 ticks
child pid 7, acc 1000000, time 2010
child pid 6, acc 812000, time 2010
child pid 5, acc 668000, time 2010
child pid 4, acc 504000, time 2010
child pid 3, acc 340000, time 2010
main: wait pids over
sched result: 1 1 2 2 3
all user-mode processes have quit.
init check memory pass.
kernel panic at kern/process/proc.c:549:
    initproc exit.
```

`main` 进程自身优先级被设为 6，但它 fork 后进入 `wait` 睡眠，不参与 CPU 竞争。Stride 下各子进程的 `acc` 随优先级提高而单调增加，相邻优先级约相差 14 万～19 万；但各值还带有约 17 万的固定偏移，因此 `acc` 与优先级并非从原点开始的严格正比关系，2s 窗口内尚未完全收敛到 `1:2:3:4:5`。由于 `MAX_TIME 2000` 与实际计时粒度、启动开销，`sched result` 归一化为 `1 1 2 2 3`，与指导书示例一致。末尾 `kernel panic ... initproc exit.` 是 `initproc` 正常完成所有用户进程回收后主动退出触发的预期提示，不属于 `user panic`，评分脚本也允许该行。

### 5.3 其他验证

- 默认 `make qemu`（执行 `exit` 用户程序）可看到 `sched class: stride_scheduler`、`exit pass.`、`all user-mode processes have quit.`、`init check memory pass.`。
- `[Test RR Scheduler]` 和 `[Test Stride Scheduler]` 均在注入到 `sched_init()` 尾部后运行并通过，说明调度类未依赖具体全局状态，单测用局部 `run_queue` 也能工作。

---

## 六、实验总结与收获

### 6.1 重要知识点与 OS 原理对应

| 本实验知识点 | OS 原理对应知识点 | 含义与关系 / 差异 |
| --- | --- | --- |
| `struct sched_class` 函数指针表、`sched_init()` 绑定调度类 | 调度器机制与策略分离、面向对象多态 | 原理强调“调度策略可插拔”；实验中用 C 函数指针模拟接口，`schedule()` 只依赖抽象接口，切换算法只改一个指针 |
| `run_queue` 链表 + 斜堆指针、`skew_heap_*` | 就绪队列、优先队列、数据结构复杂度 | 原理讲就绪队列组织方式决定调度开销；实验中 RR 用双向链表 O(1)，Stride 用斜堆 O(log n) 找最小 stride |
| `time_slice`、`proc_tick`、`need_resched` | 时间片轮转、抢占式调度、时钟中断 | 原理中时钟中断是抢占的基础；实验中 tick 只扣时间片并置标志，真正切换延迟到 Trap 返回用户态前的 `schedule()` |
| RR 调度器 | 时间片轮转、公平性、响应时间 | 原理关注公平与开销权衡；实验中所有进程（无论优先级）获得均等 CPU，验证了 `sched result 1 1 1 1 1` |
| Stride 步长、优先级、`BIG_STRIDE` | 比例份额调度、优先级调度、公平性度量 | 原理中比例公平可用权重/份额描述；实验中 `pass = BIG_STRIDE/priority`，长期调度次数正比优先级 |
| `(int32_t)(a-b)` 比较、`BIG_STRIDE=0x7FFFFFFF` | 模运算、整数溢出、环形窗口 | 原理较少展开实现细节；实验说明无符号计数器回绕时，只要差值有界，可用有符号差正确比较理论大小 |
| `proc_run()`/`switch_to`、`proc->context` | 上下文切换、内核栈、调度点 | 原理讲保存/恢复现场；实验中 `switch_to` 保存 ra/sp/s0-s11，Trap 帧保存用户寄存器，二者配合完成进程切换 |
| `wakeup_proc()` 入队、`do_fork/do_wait` 与调度配合 | 进程状态转换、阻塞/唤醒、调度队列 | 原理中阻塞进程不占 CPU、唤醒后进入就绪；实验中唤醒即入队/入堆，状态与队列必须同步维护 |

### 6.2 OS 原理中重要但本实验未覆盖（或仅简化）的知识点

1. **多核 SMP 调度**：每 CPU 运行队列、自旋锁、IPI 重调度、负载均衡、CPU 亲和性/NUMA 感知；
2. **实时调度**：EDF、RM、优先级继承/优先级反转处理、截止期保证；
3. **现代公平调度器**：Linux CFS/EEVDF 的红黑树虚拟运行时间、组调度（cgroup）与带宽控制；
4. **多级反馈队列（MLFQ）**：动态优先级提升/降低、防饥饿老化、交互/批处理区分；
5. **调度与功耗/缓存亲和性**：能效调度、缓存局部性、SMT 调度；
6. **完整 I/O 调度与阻塞模型**：本实验用户程序主要计算密集，I/O 阻塞、页错误唤醒与调度交互涉及较少；
7. **调度指标定量评估**：周转时间、带权周转时间、等待时间、响应时间、吞吐量等系统化测量（本实验只用 spin 计数近似 CPU 份额）。

### 6.3 AI 协作开发经验

1. **先写清接口契约再让 AI 生成**：把 `sched.h`、`proc.h`、`skew_heap.h` 的字段/函数签名、边界条件（空队列、优先级 0、时间片无效、重复入队）写进 prompt，AI 生成的代码才能一次通过编译和单测。
2. **重视测试桩暴露的隐含约束**：`test_lab6.c` 用 `memset` 构造 mock 进程，说明 `init` 必须自行设置 `max_time_slice`、Stride 不能假设 `run_link` 已初始化；只读正式运行路径容易忽略这些。
3. **用真实输出验证而不是只看预期**：`make grade` 初期只有 30/60，通过查看 `/tmp/lab6_grade/.qemu.out` 才发现 `DEBUG_GRADE` 的 `EOT` panic 提前终止 `priority`；另用 RR/Stride 两组实验对比 `sched result` 验证了优先级比例。
4. **环境差异单独记录**：本机 QEMU 版本与骨架默认的 loader/gdb 流程不一致，修改 `Makefile`/`grade.sh` 时保留原测试用例和判定逻辑，并在报告中明确说明，避免与课程自动评测混淆。
