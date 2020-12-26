## 单调栈  
* **739.每日温度**  
构造单调递减栈  
请根据每日 气温 列表，重新生成一个列表。对应位置的输出为：要想观测到更高的气温，至少需要等待的天数。如果气温在这之后都不会升高，请在该位置用 0 来代替。  
例如，给定一个列表 temperatures = [73, 74, 75, 71, 69, 72, 76, 73]，你的输出应该是 [1, 1, 4, 2, 1, 1, 0, 0]。

``` C
int *dailyTemperatures(int *T, int TSize, int *returnSize)
{
    int *monoStack = (int *)malloc(sizeof(int) * TSize);//动态数组
    memset(monoStack, 0, sizeof(int) * TSize);//初始化
    int stackTop = -1;
    int tIter = 0;

    int *res = (int *)malloc(sizeof(int) * TSize);
    memset(res, 0, sizeof(int) * TSize);

    while (tIter < TSize) {
        /* monoStack[stackTop]是栈顶元素在T中的下标，T[monoStack[stackTop]] 才是真正的栈顶温度 */
        while (stackTop != -1 && T[monoStack[stackTop]] < T[tIter]) {
            int r = monoStack[stackTop];
            stackTop--;
            
            res[r] = tIter - r;
        }
        monoStack[++stackTop] = tIter++;        
    }
    *returnSize = TSize;
    free(monoStack);
    return res;
}
```  
<br>

* **503.下一个更大元素II**  
给定一个循环数组（最后一个元素的下一个元素是数组的第一个元素），输出每个元素的下一个更大元素。数字 x 的下一个更大的元素是按数组遍历顺序，这个数字之后的第一个比它更大的数，这意味着你应该循环地搜索它的下一个更大的数。如果不存在，则输出 -1。
**分析：**  
从栈底到栈顶单调不增。由于给出的是循环数组，所以每个元素入栈两次，当有元素已出栈过一次时，保留第一个出栈结果。
``` C
int* nextGreaterElements(int* nums, int numsSize, int* returnSize){
    int *stack=(int *)malloc(sizeof(int) * (2*numsSize));
    int *re=(int *)malloc(sizeof(int)*numsSize);
    memset(re,-1,sizeof(int)*numsSize);
    int top=-1;
    int i;
    for(i=0;i<2*numsSize-1;i++){//循环数组寻找两次
        int index=i%numsSize;//取模防止下标溢出
        while(top!=-1 && nums[stack[top]]<nums[index]){
            re[stack[top]]=nums[index];
            top--;
        }
        stack[++top]=index;
    }
    *returnSize=numsSize;
    free(stack);
    return re;
}  
```
  
## 回文串
* **中心拓展**  
**分析：**  
枚举所有可能回文中心，用两个指针分别向左右两边拓展，当两个指针指向的元素相同的时候就拓展，否则停止拓展。考虑回文长度为奇数或偶数，回文长度为奇数回文中心一个字符，回文长度为偶数回文中心两个字符。
``` C
//官方
//长度为n字符串生成2n-1组回文中心[l,r],l=(i/2)向下取整，r=l+(i mod 2)
int countSubstrings(char * s){
    int n=strlen(s);
    int ans=0;
    int i; //中心字符计数（不是位置标号，是数量标号）
    for(i=0;i<2*n-1;i++){
        int l=i/2;
        int r=i/2+i%2; //区分奇书串和偶数串
        while(l>=0 && r<n && s[l]==s[r]){
            --l;
            ++r;
            ++ans;
        }
    }
    return ans;
}

//直接遍历回文中心
int countSubstrings(char * s){
    int n=strlen(s);
    int i,j;
    int num=0;
    for(i=0;i<n;i++){//遍历回文中心
        for(j=0;j<=1;j++){//j=0，中心一个点，j=1，中心两个点
            int l=i;
            int r=i+j;
            while(l>=0 && j<n && s[l--]==s[r++]){
                num++;
            }
        }
    }
    return num;
}
```  
* **Manacher算法**  
**分析：** 
在所有的相邻字符中间插入 \#，比如 abaa 会被处理成 \#a\#b\#a\#a\#，这样可以保证所有找到的回文串都是奇数长度的，以任意一个字符为回文中心，既可以包含原来的奇数长度的情况，也可以包含原来偶数长度的情况。
详见[leetcode](https://leetcode-cn.com/problems/palindromic-substrings/solution/hui-wen-zi-chuan-by-leetcode-solution/)  
<br>
* **动态规划**  
**分析：** 
定义`dp[i][j]`:字符串`s[i...j]`是回文串，`dp[i][j]=true`;不是回文串，`dp[i][j]=false`。  
    * 如果`s[i] == s[j]`，只要`dp[i+1][j-1]`是回文子串，那么是`dp[i][j]`也就是回文子串。
    * 如果`s[i]\ne s[j]`那么说明`dp[i][j]`必定不是回文子串。
    * 初始化，只有一个字母肯定是回文子串
    * 例外：cbbd，未计算出bb字串，因为当计算`dp[i][j]`的时候，中间已经没有`dp[i+1][j-1]`了,即当i和j相邻时添加判断条件和初始化。
``` C
int countSubstrings(char * s){
    int n=strlen(s);
    if(n==0){
        return 0;
    }
    int (*dp)[n]=(int (*)[n])malloc(sizeof(int) * n * n);//n行n列
    int re=n;
    int i,j;
    for(i=0;i< n;i++){
        dp[i][i]=1;
    }
    for(i=n-1;i>=0;i--){
        for(j=i+1;j< n;j++){
            if(s[i]==s[j]){
                if(j-i == 1){//当i和j相邻时
                    dp[i][j]=1;
                }else{
                    dp[i][j]=dp[i+1][j-1];
                }
            }else{
                dp[i][j]=0;
            }
            if(dp[i][j]==1){
                re++;
            }
        }
    }
    return re;
}
```  
  
## 任务调度器  
给你一个用字符数组 tasks 表示的 CPU 需要执行的任务列表。其中每个字母表示一种不同种类的任务。任务可以以任意顺序执行，并且每个任务都可以在 1 个单位时间内执行完。在任何一个单位时间，CPU 可以完成一个任务，或者处于待命状态。

然而，两个 相同种类 的任务之间必须有长度为整数 n 的冷却时间，因此至少有连续 n 个单位时间内 CPU 在执行不同的任务，或者在待命状态。

你需要计算完成所有任务所需要的 最短时间 
  
* **模拟方法**  
**分析**  
按照时间顺序，依次给每一个时间单位分配任务。选择剩余执行次数最多的那个任务，将每种任务的剩余执行次数尽可能平均，使得 CPU 处于待命状态的时间尽可能少。  
用**二元组 (nextValid~i~, rest~i~)** 表示第`i`个任务，其中nextValid~i~表示其因冷却限制，最早可以执行的时间rest~i~表示其剩余执行次数。初始时，所有的nextValid~i~均为1，而rest~i~即为任务`i`在数组`tasks`中出现的次数。用`time`记录当前的时间。  
我们需要选择**不在冷却中**并且**剩余执行次数最多**的那个任务，也就是说，我们需要找到满足nextValid~i~ ≤ time 的并且rest~i~最大的索引i。在这之后，我们将(nextValid~i~, rest~i~)更新为(time+n+1,rest~i~-1)。  
对于**time的更新**，我们可以选择将其不断增加1，为了减少时间复杂度，我们可以在每一次遍历之前，<u>将time更新为所有nextValid~i~中的最小值，直接「跳过」待命状态</u>，保证每一次对二元组的遍历都是有效的。只有当这个最小值大于time时，才需要这样快速更新。

```C
int leastInterval(char* tasks, int tasksSize, int n){
    int freq[26]; //记录每个任务出现频率
    memset(freq,0,sizeof(freq));
    for(int i=0;i<tasksSize;i++){
        ++freq[tasks[i]-'A'];
    }

    int m=0; // 任务总数
    int nextValid[26]; // 下一个可以执行的最早时间点
    int rest[26]; // 各个任务剩余未执行数量
    for(int i=0;i<26;i++){
        if(freq[i]>0){ // 初始化非空任务
            nextValid[m]=1; // m只记录非空任务
            rest[m++]=freq[i];
        }
    }

    int time=0; // 记录cpu时间
    for(int i=0;i<tasksSize;i++){
        ++time;
        int minNextValid=INT_MAX;
        for(int j=0;j<m;j++){
            if(rest[j]){// 如果有剩余任务
                minNextValid=fmin(minNextValid,nextValid[j]);// 寻找队列中可以最早执行的任务时间点
            }
        }
        time=fmax(time,minNextValid); // 根据下一个可以最早执行的任务时间点更新当前时间
        int best=-1; // 寻找剩余数量最多的标记
        for(int j=0;j<m;j++){
            if(rest[j] && nextValid[j] <= time){
                if(best==-1 || rest[j]>rest[best]){
                    best=j; // 寻找剩余数量最多的任务
                }
            }
        }
        nextValid[best]=time+n+1; // 执行一个best任务后更新下一次执行时间点
        --rest[best];
    }
    return time;
}
```
