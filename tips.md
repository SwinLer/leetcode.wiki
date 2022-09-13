@[toc]
### 动态数组
* 一维数组
``` C
int *monoStack = (int *)malloc(sizeof(int) * TSize);//从内存堆分配内存，未初始化
memset(monoStack, 0, sizeof(int) * TSize);//分配内存，monoStack指向的前sizeof(int) * TSize字节内存单元用0替换，内存初始化
free(monoStack);//释放内存
```
* 多维数组  
``` C
//申请地址空间连续
int (*p)[m]=(int(*)[2])malloc(sizeof(int) * n *m);//n行m列
free(p);
```
``` C
//地址空间不连续
int **p=(int **)malloc(sizeof(int *) * n);//n行m列
for(int i=0;i < n;++i){
    p[i]=(int *)malloc(sizeof(int) * m);
}
//释放空间
for(int i=0;i< n;++i){
    free(p[i]);
}
free(p);
```
``` C
//一维数组模拟二维数据
int *p = (int *)malloc(sizeof(int) * n * m);//n行m列
//数组访问
for (int i = 0; i < 5; ++i){
    for (int j = 0; j < 2; ++j){
        //输出数组每个元素地址
        printf("%p\n", &p[i*2+j]);
    }
}
free(p);
```
  
### 标准快排  
**`qsort`函数**
`void qsort(void* base,size_t num,size_t width,int(__cdecl*compare)(const void*,const void*));`  
**参数：**     

    1. 待排序数组，排序之后的结果仍放在这个数组中    
    2. 数组中待排序元素数量
    3. 各元素的占用空间大小（单位为字节）
    4. 指向函数的指针，用于确定排序的顺序（需要用户自定义一个比较函数）
**比较函数：**`int cmp(const void *a, const void *b)`  
* int型数组
```C
int num[100];
int cmp_int(const void* _a , const void* _b)　　//参数格式固定
{
    int* a = (int*)_a;    //强制类型转换
    int* b = (int*)_b;
    return *a - *b;　　
}

qsort(num,100,sizeof(num[0]),cmp_int);
```
* char型数组
```C
char word[100];
int cmp_char(const void* _a , const void* _b)　　//参数格式固定
{
    char* a = (char*)_a;    //强制类型转换
    char* b = (char*)_b;
    return *a - *b;　　
}

qsort(word,100,sizeof(word[0]),cmp_char); 
```
* double型数组
```C
double in[100];
int cmp_double(const void* _a , const void* _b)　　//参数格式固定
{
    double* a = (double*)_a;    //强制类型转换
    double* b = (double*)_b;
    return *a > *b ? 1 : -1;　  //特别注意
}

qsort(in,100,sizeof(in[0]),cmp_double); 
```  
* 字符串排序
```C
char word[100][10];
int cmp_string(const void* _a , const void* _b)　　//参数格式固定
{
    char* a = (char*)_a;　　//强制类型转换
    char* b = (char*)_b;
    return strcmp(a,b);
}

qsort(word,100,sizeof(word[0]),cmp_string); 
```   
   
### 哈希表   
* `#include "uthash.h"`  
* 定义哈希结构体  
``` C
typedef struct{
    char *key; // 字符串型key
    int value; // value
    UT_hash_handle hh;
} Hash;

Hash *hash;
```  
   
### 指针  
* `int*`:   
    - 指向int的指针   
    - 一维数组，见[动态数组](#动态数组)  
* `int**`:  
    - 指向 指向int指针 的指针  
    - 二维数组   
* `struct node*`:   
    - 指向结构体的指针   
    - 存储结构体元素的数组   
* `struct node**`:  
    - 指向 指向结构体指针 的指针  
    - 一维数组，内部元素为指向结构体的指针，即存储指针的数组  
    - 二维数组，内部元素为结构体元素  

     
### 解决树的问题   
* bfs：队列  
* dfs：递归   
   
### error: initializer element is not constant [solution.c]  
- 全局变量c的值不能在编译时确定，要在执行是确定  
- C语言标准：全局变量(external variable)和静态变量 (static variable)的初始化式必须为常量表达式   
``` C  
// 错误代码  

#include <stdio.h>  
int a = 1;  
int b = 2;  
int c = a+b; // c符值错误  
char * p1 = (char *) malloc(10); // 全局变量符值错误

//  正确代码
#include <stdio.h>  
int a = 1;  
int b = 2;  
int c;// 只声明c
char * p1; // 只声明，此处在编译时确定全局变量的值

int main(){
    c = a + b;
    p1 = (char *) malloc(10);// 在程序运行时分配内存
}
```  
