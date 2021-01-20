## 第二章 C/C++入门  
* **数据类型**   
    - bool：0或1（输出时为%d）   
* **输入输出（printf，scanf）**   
    - scanf：除%c外其他格式符到输入以空白符（空格，Tab）为结束判断标志，自动跳过空格；字符数组使用%s读入到时候以空格和换行为读入结束标志（表格见书）   
    - printf：**double**输出格式为%f，scanf中是%lf   
    - 输出格式(prints)： 
        1. %md 高位空格补齐（超出m位不变）   
        2. %0md 高位0补齐   
        3. %.mf 浮点数保留m位小数输出，使用“**四舍六入五成双**”（即保留XX位小数，精确到小数点后XX位）；**四舍五入**使用round函数   
* **输入输出（getchar，putchar）**   
    - getchar：可识别换行符   
* **typedef**   
    - typedef 原名 别名   
* **math函数**   
    - fabs：绝对值   
    - floor（double x）：向下取整（返回double）  
    - ceil（double x）：向上取整   
    - pow（double r，double p）：返回（double）r<sup>p</sup>   
    - sqrt（double x）：算术平方根    
    - log（double x）：以自然数为底的对数（C语言无任意底对数，使用换底公式   
    - sin，cos，tan   
    - asin，acos，atan（反）   
    - round（double x）：四舍五入   
* **if**   
    - “m!=0”：省略写为（m）  
    - “m==0”：省略写为（!m）   
* **数组**   
    - 一维数组：   
        1. 数组大小为整数常量，不能为变量   
        2. 数组部分赋值，其余未赋值元素默认为**0**；数组一开始未赋初值，数组每个元素可能为**随机数**；若整个数组赋值0，使用如下：  
``` C  
int a[10] = {0};   
int a[10] = {};   
```     
        3. 冒泡排序：通过交换把当前剩余元素最大值移动到一段    
``` C   
int main(){
    int a[10] = {3, 1, 4, 5, 2}   
    for(int I = 1;I < 4; i++){
        for(int j = 0; j < 5 - i; j++){
            if(a[j] > a[j + 1]){
                int temp = a[j];
                a[j] = a[j + 1];   
                a[j + ] = temp;
            }
        }
    }
    for(int i = 0; i < 5; i++){
        printf(“%d”, a[i]);
    }
    return 0;
}
```  
    - 二维数组：初始化`int a[5][6] = {{3,1,2},{8,4},{},{1,2,3,4,5}};`   
