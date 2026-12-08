goal2-process.md

深入理解 OS 内核存储器与虚拟存储管理的原理或实现

在学习内存管理之前，我简单以为内存就是一块存放程序和数据的高速空间。随着课程推进和实验练习，我才意识到内存管理是操作系统核心模块之一，它要兼顾内存利用率、程序隔离、地址转换、访问速度、磁盘交换等很多问题。下面我从分配方式、地址映射、页表、快表、虚拟内存、页面置换这几个角度整理学习内容，同时配上几段自己调试跑过的代码。

一、连续内存分配与碎片问题

最早的内存方案是连续分配，分为单一连续分配、固定分区、动态分区。单一连续分配只支持一个进程，实现最简单，资源浪费严重。固定分区提前划分好大小固定的分区，支持多道程序，但是会产生内部碎片：进程占用分区一部分，剩下的空间无法分给别的进程。动态分区按照进程实际需要分配一块连续空闲区域，没有内部碎片，但反复申请释放之后空闲空间被打散，产生外部碎片。就算空闲总容量足够，没有连续大块空间，进程还是无法装入。

我们可以写一段简易代码模拟动态分区的最先适应分配算法，观察碎片怎么产生：
#include <stdio.h>
#define MAX_BLOCK 5

typedef struct {
    int start;
    int size;
    int used;
} Block;

void printBlock(Block blk[], int n) {
    for(int i = 0; i < n; i++){
        printf("块%d：起始%d，大小%d，%s\n",i,blk[i].start,blk[i].size, blk[i].used?"已占用":"空闲");
    }
}

int firstFit(Block blk[], int n, int reqSize) {
    for(int i = 0; i < n; i++){
        if(!blk[i].used && blk[i].size >= reqSize){
            if(blk[i].size > reqSize){
                Block newB = {blk[i].start + reqSize, blk[i].size - reqSize, 0};
                blk[i].size = reqSize;
                blk[i].used = 1;
                for(int j = MAX_BLOCK - 1; j > i; j--) blk[j] = blk[j-1];
                blk[i+1] = newB;
            }else{
                blk[i].used = 1;
            }
            return 1;
        }
    }
    return 0;
}

int main(void) {
    Block block[MAX_BLOCK] = {
        {0,100,0},
        {100,80,0},
        {180,120,0},
        {300,60,0},
        {360,40,0}
    };
    printf("初始分区状态：\n");
    printBlock(block, MAX_BLOCK);

    firstFit(block, MAX_BLOCK, 50);
    printf("\n申请50之后：\n");
    printBlock(block, MAX_BLOCK);

    firstFit(block, MAX_BLOCK, 70);
    printf("\n再申请70之后：\n");
    printBlock(block, MAX_BLOCK);
    return 0;
}
运行后能看到大块空闲区域被拆分，慢慢出现很多小块空闲，也就是外部碎片。最佳适应、最坏适应只是挑选空闲块的策略不同，都无法彻底消除外部碎片，这也是分页机制出现的原因。

二、分页、地址转换与页表

分页管理把物理内存切成固定大小的页框，进程逻辑地址空间切为同样大小的页面。页面不需要连续放在物理内存，依靠页表记录【页号→页框号】映射。逻辑地址拆成两部分：高位是页号，低位是页内偏移。页号查表得到物理页框号，和偏移拼接得到最终物理地址。

下面这段模拟分页地址转换：
#include <stdio.h>
#define PAGE_SIZE 16
// 页表：页号 -> 页框号
int pageTable[] = {2,0,5,3};

void transAddr(int logicAddr) {
    int pageNo = logicAddr / PAGE_SIZE;
    int offset = logicAddr % PAGE_SIZE;
    if(pageNo >= sizeof(pageTable)/sizeof(int)){
        printf("地址越界！\n");
        return;
    }
    int frameNo = pageTable[pageNo];
    int phyAddr = frameNo * PAGE_SIZE + offset;
    printf("逻辑地址：%d  页号：%d 偏移：%d  页框号：%d 物理地址：%d\n",
            logicAddr, pageNo, offset, frameNo, phyAddr);
}

int main(void) {
    transAddr(5);
    transAddr(20);
    transAddr(35);
    return 0;
}
每次地址转换本来都要访问内存里的页表，速度会变慢。所以硬件引入快表 TLB，缓存近期高频访问的页表项。先查快表，命中就不用访问内存页表，大幅提升地址转换速度。

分段机制和分页不一样，分段是按照程序逻辑模块划分：代码段、数据段、栈段，段长可变，方便共享、权限控制，但依旧存在外部碎片。段页式结合两者，先分段，段内部再分页，是很多现代系统的设计思路。

三、虚拟内存与缺页中断

虚拟内存的核心思想是部分装入、按需调页，不需要一次性把整个程序全部加载进物理内存。程序运行时只有当前需要的页面放在内存，其余页面保存在磁盘交换分区。当 CPU 访问的页面不在内存时，触发缺页中断，操作系统进入内核处理：找到空闲页框，把磁盘上对应的页面读入内存，更新页表标记有效位，之后程序继续运行。

如果内存已经装满，就必须执行页面置换，选出一个页面换出去，腾出空间。这里写三个常用置换算法的模拟代码。

1. FIFO 先进先出置换

按照页面调入内存的先后顺序淘汰，实现最简单，但会出现 Belady 异常：分配页框变多，缺页次数反而上升。
#include <stdio.h>
#define FRAME_NUM 3

int isExist(int arr[], int val, int n) {
    for(int i=0;i<n;i++) if(arr[i]==val) return 1;
    return 0;
}

int main(void) {
    int access[] = {1,2,3,4,1,2,5,1,2,3,4,5};
    int frame[FRAME_NUM];
    int ptr = 0, fault = 0;
    for(int i=0;i<FRAME_NUM;i++) frame[i] = -1;

    int total = sizeof(access)/sizeof(int);
    for(int i=0;i<total;i++){
        int cur = access[i];
        if(!isExist(frame, cur, FRAME_NUM)){
            fault++;
            frame[ptr] = cur;
            ptr = (ptr + 1) % FRAME_NUM;
        }
        printf("访问%d | 内存：",cur);
        for(int k=0;k<FRAME_NUM;k++) printf("%d ",frame[k]);
        printf("\n");
    }
    printf("FIFO 缺页总数：%d\n", fault);
    return 0;
}
2. LRU 最近最少使用置换

淘汰最长时间没有被访问的页面，实际效果很接近理论最优 OPT。Linux 内存回收机制大量参考这个思路。
#include <stdio.h>
#define FRAME 3

int find(int f[], int v) {
    for(int i=0;i<FRAME;i++) if(f[i]==v) return i;
    return -1;
}

void refresh(int f[], int pos) {
    int tmp = f[pos];
    for(int i=pos;i<FRAME-1;i++) f[i]=f[i+1];
    f[FRAME-1] = tmp;
}

int main(void) {
    int seq[] = {7,0,1,2,0,3,0,4,2,3,0,3,2};
    int frame[FRAME];
    int cnt = 0, fault = 0;
    for(int i=0;i<FRAME;i++) frame[i] = -1;
    int len = sizeof(seq)/sizeof(int);

    for(int i=0;i<len;i++){
        int cur = seq[i];
        int p = find(frame, cur);
        if(p != -1){
            refresh(frame, p);
        }else{
            fault++;
            if(cnt < FRAME){
                frame[cnt++] = cur;
            }else{
                for(int j=0;j<FRAME-1;j++) frame[j] = frame[j+1];
                frame[FRAME-1] = cur;
            }
        }
        printf("访问 %d，页框：",cur);
        for(int j=0;j<FRAME;j++) printf("%d ",frame[j]);
        printf("\n");
    }
    printf("LRU 缺页次数：%d\n",fault);
    return 0;
}
3. OPT 最优置换（理论参考）

淘汰未来最久才访问的页面，缺页次数最少，但是程序运行前无法预知未来访问序列，只能用来对比参考。
#include <stdio.h>
#define FRAME 3

int exist(int f[], int v) {
    for(int i=0;i<FRAME;i++) if(f[i]==v) return 1;
    return 0;
}

int chooseReplace(int f[], int seq[], int now, int len) {
    int res = 0;
    int farthest = now;
    for(int i=0;i<FRAME;i++){
        int j;
        for(j = now; j < len; j++){
            if(seq[j] == f[i]) break;
        }
        if(j > farthest){
            farthest = j;
            res = i;
        }
    }
    return res;
}

int main(void) {
    int seq[] = {7,0,1,2,0,3,0,4,2,3,0,3,2};
    int frame[FRAME];
    int fault = 0, cnt = 0;
    int len = sizeof(seq)/sizeof(int);
    for(int i=0;i<FRAME;i++) frame[i] = -1;

    for(int i=0;i<len;i++){
        int cur = seq[i];
        if(exist(frame, cur)) continue;
        fault++;
        if(cnt < FRAME){
            frame[cnt++] = cur;
        }else{
            int pos = chooseReplace(frame, seq, i+1, len);
            frame[pos] = cur;
        }
        printf("访问%d 内存：",cur);
        for(int k=0;k<FRAME;k++) printf("%d ",frame[k]);
        printf("\n");
    }
    printf("OPT 缺页次数：%d\n",fault);
    return 0;
}
四、内存保护、抖动与总结

除了分配和置换，内存管理还要做内存保护。每个进程拥有独立虚拟地址空间，页表、段表附带权限位，标记可读、可写、可执行。一旦进程访问没有权限或者不在地址空间内的位置，就触发异常，防止一个进程破坏别的进程。

如果缺页频率太高，系统绝大多数时间消耗在磁盘换页上，进程几乎无法推进，这就是抖动。一般是分配给进程的页框太少，或者页面访问局部性很差造成的。

综合来看，内存管理这条线是一步步迭代的：连续分配解决多道运行，但是碎片严重；分页分段实现离散分配，减少碎片；虚拟内存进一步扩大地址空间、支持部分加载；快表、置换算法用来平衡速度和内存容量。上面几段代码分别模拟分区分配、地址转换、三种经典页面置换算法，跑起来之后，我对缺页、淘汰、碎片这些概念理解清楚很多。操作系统就是通过这套机制，用有限的物理内存，给每个进程营造出独占一大块连续内存的假象，支撑多任务并发运行。
