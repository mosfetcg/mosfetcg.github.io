---
layout: math_variant
title:  "(C)calculusExt"
author: mosfet
category: mathc
tags: academic hidden
---

<nav class="content-nav x la dspln dsplb-md">
<a href="#top">返回/</a>
<a href="#dc4-应用">DC应用杂项/</a>
<a href="#top">返回/</a>
</nav>

```
Differential Calculus     u4~u6 26.9.24✅
Integral Calculus         不在本文范围
Multivariable calculus    不在本文范围
```
`▼`本章内容稍非核心，称为外部资料。但它们依旧是确定的，所以可以放在这里。  

## 表达式快速参考
```ruby
```

## DC4. 应用
#### 隐式和参数方程
隐式方程(implicit equation)只是多个相关量之间的直接约束等式，例如(x²+y²+z²=1)。  
在这里，显然x受到其他两个量的影响，将x进行孤立的等式称为显式(即一般的显式函数x= f(y,z))，但在复杂的隐式方程中，通常客观原因上无法进行显式表达，往往直接使用隐式方程来表达关系。  
约束表达为：  
```ruby
F(x,y,z) = 0
```

参数方程(parametric equations)是一组多变量各自与相同单组"参数"的约束。例如(x=t, y=2t)。  
约束表达为：
```ruby
p(t) = [f(t),g(t),h(t)]
```

#### 隐式差分
那么，能否研究圆中的x如何引起y的变化？不使用显式变形，直接对隐式整个表达式(x²+y²、1)以dx进行差分。对于dy²/dx这项，尽管x<=>y，如果是dy/dx看上去就跟普通的没什么区别，但y²(x->y->y²)记得要用链式拆开。  
```ruby
d(x²+y²)/dx = 0
2x + dy²/dx = 0
2x + Dy²yDyx= 0
2x + 2y Dyx = 0
        Dyx = -x/y
```

#### 参数差分
因为参数对多变量的影响，要研究多变量之间的变化，则先知道参数对某个变量的变化。如：  
```ruby
dy/dx = dy/dt / dx/dt
```
如果差分的是参数，那么[p(t+dt)-p(t)]/dt，操作结果实际上也是个分量的组的结果，每个等于它们各自的对dt的差分。  

#### 二阶微斜度(second derivative)
对微斜度的第二次差分。`d[dy/dx] / dx`；标准符号为`d²y/dx²`可能有点奇怪。派生表达式记为`D²fxx = D(Dfxx)x`。  
如：D²(x^3+2x^2)x = 6x+4。   

#### 洛必达法(L'Hôpital's)
求解0/0、∞/∞型的极限的快捷工具。我们对证明没有兴趣。  
```ruby
if limx->c|f or g both = 0 or ∞

then limx->c|fx/gx = limx->c|Dfxx/Dgxx 
```

#### 均值定理(mean value theorem)
曲线在**a..b**关闭域上可找到这两点的平均变化率(a,b的斜度)相等的一个点(该微斜度等于它)。  
我不证明此定理，而且此结果是很明显直觉的，代数上请派生评估其位置。  

#### 极值定理(extreme value theorem)
曲线在**a..b**关闭域上必定存在一个最大最小值。  
我不证明此定理，而且此结果是很明显直觉的。  