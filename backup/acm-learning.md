# 输入
## 一行若干数：
```
int x;
while(cin >> x){
}
```
## n行若干数：
```
int n;
while(cin >> n){ 
    for(int i=0;i<n;i++){
        cin >> arr[i];
    }
}
```
## 若干行若干数：
```
#include \<iostream\>
#include \<string\>
#include \<sstream\>
#include \<vector\>
using namespace std;

int main(){
    string line;
    while(getline(cin, line)){
        stringstream ss(line);
        vector<int> v; 
        int num;
        while(ss >> num){
            v.push_back(num);
        }
        for(int i = 0; i < v.size(); i++){
            if(i != 0) cout << " ";    //输入空格（末尾无空格）
            cout << v[i];
        }
        cout << endl;
    }
    return 0;
}
```
## 加快读入
````
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
````
# 前置数学

1.  变量类型的设计：int or double,int or long long... 注意输入数据范围，也可通过乘除顺序的改变控制范围(int~2e+9)
2.  边界数据值（特值），注意输入数据边界
3.  算法的复杂度(时间，空间（是否原地）)，打表防超时
4. 数学学习（数论，图论）{
(a+b)%n==(a%n+b%n)%n
(a*b)%m=(a%m*b%m)%m
......
}
lcm=a*b/gcd(a,b)
gcd数(a,b){
````
   //a大b小
while(b!=0){
int t=a%b;
a=b;
b=t;
}
return a;
}
````
# 查并集

## 表示方法：
set[i]==i,则i表示是该集合的根
set[i]==j,表示j是i的节点

## 查找根
````
int find(int x){
while(set[x]!=x){
x=set[x];
}
return x;
}
````

## 合并根
````
void merge(int x,int y){
int fx=find(x);
int fy=find(y);
if(fx!=fy){
set[fx]=fy;
}
}
````

# 贪心&递推
## 贪心
局部最优->全局最优
......
## 递推
选取分类讨论量：
种类（类型），合法性，子问题（卡特兰数：C(2n n)/n+1（A肯定比B在过程中多，分块......））
先设置return条件再设置具体细节
......

# 二分
## 二分查找(要求有序)
````
int find(int *a,int key,int l){
int left=0;
int right=l-1;
while(left<=right){
int mid=(left+right)/2;
if(a[mid]==key)
return mid;
else if(a[mid]>key)
right=mid-1;
}
else
left=mid+1;
return -1;
}
````
## 三分查找(凹凸性)
````
//以凸函数找极大值为例
double left=0;
double right=x-1;
int n= //精度
while(n--){
double lmid=(2left+right)/3;
double rmid=(left+2right)/3;
if(lmid>=rmid)
right=rmid;
else
left=lmid;
}
return (l+r)/2;
````
## 二分答案
问题具有单调性且存在上下界，可每次进行二分查找判断是否满足条件

# 常见STL or ALGORITHM
## vector
v.push_back(x);       // void
v.pop_back();         // void
v.size();             // size_t，元素个数
v.empty();            // bool，是否为空
v.front();            // 引用，第一个元素
v.back();             // 引用，最后一个元素
v[i];                 // 引用，第 i 个元素
v.begin();            // 迭代器
v.end();              // 迭代器
v.insert(it, x);      // 迭代器，指向新插入元素
v.erase(it);          // 迭代器，指向删除后的下一个元素
v.clear();            // void
## string
s.size();             // size_t
s.length();           // size_t
s.empty();            // bool
s[i];                 // char&
s.push_back(c);       // void
s.append(t);          // string&
s.insert(pos, t);     // string&
s.erase(pos, len);     // string&
s.substr(pos, len);    // string，截取子串
s.find(t);            // size_t，找到返回下标；找不到返回 string::npos
s.c_str();            // const char*
s + t;                // string
## stack
st.push(x);           // void
st.pop();             // void
st.top();             // 引用，栈顶元素
st.size();            // size_t
st.empty();           // bool
## queue
q.push(x);            // void
q.pop();              // void
q.front();            // 队首元素
q.back();             // 队尾元素
q.size();             // size_t
q.empty();            // bool
## set / map
s.insert(x);
// set：pair<iterator, bool>
// bool 表示是否插入成功

s.erase(it);          // 迭代器（C++11 后）
s.erase(x);           // size_t，删除的元素数量
s.find(x);            // 迭代器；找不到返回 end()
s.count(x);           // size_t，元素出现次数
s.empty();            // bool
s.size();             // size_t

## map
m[key];               // 若不存在则插入，并返回对应值的引用
m[key] = value;       // 给对应值赋值
m.find(key);          // 迭代器；找不到返回 end()
m.count(key);         // size_t，通常为 0 或 1

## algorithm
sort(begin, end);              // void
reverse(begin, end);          // void
find(begin, end, value);      // 迭代器；找不到返回 end()
count(begin, end, value);     // 对应类型，通常是 size_t
next_permutation(begin, end); // bool,end为最大排序

# 前缀和，差分
## 前缀和
````
//已知a[i]
int p[i];
p[0]=0;
for(int t=0;t<i;t++){
p[t]+=a[i];
}
````
## 差分
````
//已知a[i]
int p[i];
for(int t=i-1;t>=1;t--){
p[t]=a[t]-a[t-1];
}
````
#动态规划
从头到尾->从尾到头（子问题拆解） （数轴，数塔 ）
从前到后累加（前一个......前n个）

# 背包问题
## 01背包
````
//为防止数据覆盖，从后往前遍历
//dp[]储存价值兼容量，w[]储存物品体积,v[]储存物品价值
for(int t=1;t<=n;t++){
for(int p=V;p>=w[t];p--){
dp[p]=max{dp[p],dp[p-w[t]]+v[t]}
}
}
````
## 完全背包
从前往后遍历即可（要覆盖）
## 多重背包（每个物体有限个）
思路：把有限个物品用二进制拆分
n=1+2+4+8+......+余项
````
int t=1;
while(n>=t){
w[cnt]=a*t;
v[cnt]=b*t;
cnt++;
x-=t;
t*=2;
}
if(x){     //余项
w[cnt]=a*x;
v[cnt]=b*x;
cnt++;
}
````
## 多维背包（加参数）
思路：数组升维

# 快速幂
//a^n
1.多重背包思想，十进制转二进制
````
long long r=1;
while(n!=0){
if(n%2==1){     //二进制尾位是1
r*=a;
}
a*=a;
n/=2;
}
return r;
````
# 幂取模
````
// 1 2 处防止a或a*a过大（对某个数多次取模运算不会改变结果，反而能防止数值爆炸）
long long r=1;
a=a%m;   // 1
while(n!=0){
if(n%2==1){     //二进制尾位是1
r=(r*a)%m;
}
a=(a*a)%m;   //  2
n/=2;
}
return r;
````
# 多项式优化：
````
//h=a1*b^n+a2*b^n-1......
int h=0;
while(int i=0;i<n;i++){
h=h*b+a;
}
`````
# bfs（最短路径）
利用队列搜索树（二叉树），图
把问题转换成树/图状态（状态转移）
额外状态数组避免重复计算
````
struct cur,nex;
······
queue <struct> q;
vector<int>vis{0};   //判断是否重复
q.push(cur)
while(!q.empty()){
cur=q.front();   //更新cur
q.pop();
if(cur.···==···)
···
nex=····   //设置nex，注意剪枝，最后把nex放入q进行更新
}

````
多向数组：
````
int dir[4][2]={{0,-1},{0,1},{1,0},{-1,0}};  //4 2表示四个方向二维，存储位移大小
//（x1,y1）->（x2,y2）
for(int t=0;t<4;i++){
x2=x1+dir[i][0];
y2=y1+dir[i][1];
}
````

# 素数筛
## 暴力 for i=2 to i*i<=n
## 埃式筛（素数的倍数是合数）
 ````
vector<bool>isprime(n+1,true);
for(int p=2;p*p<=n;p++){
if(isprime[p]){
for(int i=p*p;i<=n;i+=p){  //精髓：i=p*p（防止部分公倍数重叠）
isprime[i]=false;
}
}
} 
````
 # kmp
通过对字串的标记方便遍历（字串不回退）
## next数表（相同前后缀）
````
int next[n];
next[0]=0;
next[1]=0;
int j=0;    // i表示主串 j表示副串
for(int t=1;t<=n;t++){
while(j>0&&T[i]!=T[j]){
j=next[j];
}
if(T[i]==T[j]){
j++;
}
}
next[i+1]=j;
````
## 匹配
````
int j=0;
for(int i=1;i<=n;i++){
while(j>0&&P[i]!=T[j]){
j=next[j];
}
if(P[i]==T[j]){
j++;
}
if(j==m){
cout<<i-n+1;
j=next[j];
}
}
````

# dfs(深搜)
## 全排列
````
void dfs(int step){
if(step==n+1){   //结束递推
for(int i=0;i<n;i++){
cout<<num[i];
}
return;
}
for(int t=1;t<=n;i++){
if(vis[i]==0){
num[step]=i;
vis[i]=1;
dfs(step+1);
vis[i]=0;   //  ！！！回溯
}
}
````
也可以在main里对一些情况进行剪枝
**回溯**

# 二分匹配
匈牙利算法：
**dfs**找点的最终匹配
结论：二分图最小顶点覆盖==最大匹配数

# 组合博弈
记忆化dfs:
全局设数组储存：
````
if(a[n])
return a[n];  //避免多次计算某个值
//  注意把a[n]存储下来
````
关键：必败点（输或即将输的点），必胜点（下一步对方会败）
若某步时后面所有的走法都会落入N则为P
步骤：罗列节点，试图找出周期
nim-sum:n位数异或（^）和为0即为必败点
sg函数：sg(x）：去除x节点的后继节点sg值的最小非负整数（最末节点为0）  **sg(x)=0为必败点**
若一个图游戏由若干个子图游戏组成，则SG=各个子游戏sg的异或和
````
int sg(int p){  //p为牌数
bool g[100]{0};
for(int i<0;i<k;i++){   //k为拿取的种数
int t=p-a[i];  //a为某种数取的数量，在main里有sort排序
if(t<0)
break;
if(f[t]==-1)
f[t]=sg(t);
g[f[t]]=1;
}
for(int i=0;;i++){   //筛最小非负整数
if(!g[i])
return i;
}
}
// main里可用int s=0; s=s^f[t];进行判断
````
# 高精度
当long long也无法存放数值时：
## 加法：
把一个大数转化为字符串，用vector倒序记录位数，逢十进一，然后倒序输出结果
````
                int carry=0;
                for(int p,q=0;p<=k||q<=j||carry;){  //carry判断是否进制时操作
                    int sum=carry;
                    if (p <= k) sum += s[i-1][p] - '0';
                    if (q <= j) sum += s[i-2][q] - '0';
                    if(sum>9){
                        carry=sum/10;
                        sum=sum%10;
                    }
                    else{
                        carry=0;
                    }
                    s[i]=s[i]+(char)('0'+sum);
                    p++;
                    q++;
                }
````
# 线段树

# 树状数组

# 字符串哈希&&哈希
散列函数**映射**
问题1：连续大位置导致空间浪费
直接定址法：
H（key）=a*key+b(特殊情况a=1,b=0)
问题2：数据过于散乱
除留余数法：
H（key）=key%p(p一般取小于等于表长的最大质数）
问题三：除余时出现冲突
开放定址法：
线性探测法为冲突数找存放位置：规定表尾的下一位是表头，把冲突数放到原数后的第一个空位，装填因子=装填数/表长
删除时把删除位置装上标记防止搜索时截断
平方探测：把表厂设为4n+3的质数，在冲突点按照1*1，-1*1，2*2，-2*2......进行探测，依旧表尾的下一位是表头
拉链法：
把数组变成链表，每个数据格存指针，类似与链表存储
字符串映射：（n个长度为m的字符串）
选定k,p（很大质数)
f(abcd......)=a*k^n-1+b*k^n-2......(映射)，把较大数取模防爆
双哈希防冲突：
设计f1,f2.利用pair<>设计双重取值（需要头文件utility）,等效平方倍区间
# 双指针
奇偶双指针（根据某“靶子”交换）
首尾双指针（适用于有序数组）
# 拓扑排序
画有向图，将**入度**为0，1，2...依次排序（找0入度，删边之后1入度再变0入度）
图：邻接矩阵->邻接表：用struct结构储存出入度和权值，用vector<struct>
# 最短路问题
## Dijkstra算法（某一个到任意一个）
从原点出发到临近v1点：
最短路径：权值最小的一条
次短路：权值第二小的一条；经过最短路径后再到该点
......类似dp思想
1）dist[p]=Map[v0][p]/标记大数据（表示还没有到达路径）   //原点到各个点的距离
2）更新数组dist[p]=min{dist[p],Map[vi][k]+dist[vi]}
关键路径：相反：max{......,......}