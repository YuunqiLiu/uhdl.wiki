
# 基本原理


## DSL

UHDL是基于Python实现的一个内部DSL。

所谓DSL，即Domain Specific Language,领域特定语言。领域特定语言是一种为特定领域设计的，具有受限表达性的编程语言。verilog作为一种HDL，就是DSL的一员。与DSL相对应的一个词汇是GPL，即General Purpose Language，通用编程语言。C、Python、JAVA都是GPL。

相对于GPL而言，DSL牺牲了对事物的表达能力，它只能表达特性的一些事物。而它的好处在于对于特定事物的表达能力很强。


## 内部DSL

简单来说，DSL可以分为内部DSL和外部DSL。

所谓外部DSL，即不依赖于现有的语言，重新设计一种语言。这个语言拥有自己的词法、语法等等等。例如verilog就是一种外部DSL，它不依赖于其它语言而存在。外部DSL的好处在于你可以做你想做的任何事情，坏处就在于你需要自己实现编译器或者解释器，需要自己构建各种数据类型，需要从头构建生态等等等。

所谓内部DSL，即内嵌在现有的语言中的DSL。虽然称之为DSL，但是这种东西其实也可以称之为某个语言下的一个库或包。内部DSL其实就是在某个语言内实现的一些类和方法，通过调用这些类和方法，可以快速地完成对某类特定事物的描述。

UHDL基于Python实现，所以事实上所谓使用UHDL，就是在使用Python下的UHDL包。

## UHDL表达电路的方式

对于数字电路，UHDL描述的是它的结构模型。UHDL通过构建各种类来表达各种类型的电路元素，例如对于一个`module`而言，UHDL使用`Component`类来表达。在UHDL中，创建一个模块就是继承`Component`来写一个子类。而电路之间的包含关系，UHDL使用对象之间的从属关系来表达。

例如，在verilog中，若模块的层次关系如下：

```
    top
        sub u_sub0
        sub u_sub1
```

即一个top模块包含两个模块的实例化，分别是由sub实例化的u_sub0和u_sub1。

那么在UHDL中，它的表现形式为存在一个继承自`Component`的子类top，从这个类型中实例化出的对象在初始化过程中就会被赋予两个成员变量，分别是类型为`sub`，名称为`u_sub0`的对象。和类型为`sub`，名称为`u_sub1`的对象。

与模块与模块吉间的从属关系类似，UHDL中，电路的所有信号线、寄存器、组合逻辑电路、端口，都通过一样的方式表达从属关系。

因此在UHDL中，一个电路由一棵树表达，这颗树的根节点的类型必然为`Component`。

这里举一个例子，如下verilog:

```
module top(
    input   din,
    output  dout
);

    wire dinter;

    sub u_sub0(
        .din(din),
        .dout(dinter));
    
    sub u_sub1(
        .din(dinter),
        .dout(dout));

endmodule

module sub(
    input   din,
    output  dout
);

    assign dout = ~din;

endmodule

```

在UHDL中,这个电路表达为如下结构：

![avatar](./pic_basic_principle/demo_basic_principle.jpg)


图中的圆形表示了具有名称的电路元素，包括了`Component`、`Input`、`Output`和`Wire`。分别对应了verilog中的`module`、`input`、`output`和`wire`。

图中的方形表达了不具有名称的电路元素，例如sub模块中表达的反相器。

它们都在树中，黑色的线表示了它们的从属关系，它们之间是可以互相索引的。

而图中棕色的线，则表示了它们之间的电路连接关系。在UHDL的实现中，这个棕色的线表示了两个元素之间可以互相索引。

## UHDL实现这种表达的方式

UHDL基于Python实现，只需要定义几个类型，就可以完成这个树的构建，自然地形成又父节点到子节点的正向索引。

为了让子节点也能寻址到父节点，在所有的UHDL类型中重定义__setattr__方法。在方法中判断如果加入的新成员也是UHDL类型，那么为它赋值反向索引的引用即可。

电路连接关系之间的双向索引也类似，在相关方法中互相赋值引用就可以了。

实现很简单！