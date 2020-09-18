# Quick Start

- [必要的说明](#必要的说明)
- [安装](#安装)
- [利用UHDL描述电路](#利用UHDL描述电路)
- [充分利用python的特性](#充分利用python的特性)

## 必要的说明

UHDL可以被称为是一种硬件描述语言，因为它为用户提供了描述硬件的必要能力。但本质上它是python内的一个类库，用户在使用UHDL时，本质上是在写python代码。

如果你熟悉python，那么你将很容易理解UHDL采用了怎样的方式对电路进行建模，并为你提供描述电路的必要方法。UHDL同样提供了具有极大灵活度的接口让你在描述电路的过程中使用复杂的控制结构、读写配置文件、甚至于链接外部进程获取信息构建电路。

如果你不熟悉python，那么在一开始请先忽略一些总会出现的“惯例”性质的字符串，你只需要知道它总是该在那里，任何时候都该写上，就像verilog中的固定语法一样。除此之外，你只需要遵守python最基本的一些规则，比如该打TAB的时候打TAB之类。相信python也远比绝大部分语言来得更友好，有合适的debug工具和error report引导你遵守这些最基本的规则。但对于真正发挥UHDL的价值而言，略微熟悉python仍旧是必要的。在其它章节中，我们将会默认用户理解我们使用到的python特性。

UHDL的最终产物是verilog，UHDL内部包含了大部分必要的检查，例如位宽是否匹配等等。UHDL力图保障它生产的verilog是能够直接通过编译，并只具有很少的lint错误的。如果你得到了无法通过编译或有lint错误的verilog，请与我们联系，我们会尽快修复问题。

简而言之，UHDL的最基本功能是替代verilog，描述一些仅依靠verilog难以描述的电路。它还有很多别的功能，请移步其它页面阅览。

## 安装
从[https://github.com/YuunqiLiu/uhdl_core.git](https://github.com/YuunqiLiu/uhdl_core.git)获取源代码，将代码包改名为uhdl，并将源代码包添加到工程文件夹或`PYTONPATH`搜索目录下，并使用`import`语句导入uhdl库。
```
from uhdl            import *
```

## 使用UHDL描述电路

这一节将会展示用UHDL描述电路的基本例子。

```
class Adder(Component):                     #与verilog中的module类似，UHDL中电路的最小集合为Component
                                            #在开始描述电路前，要声明一个Component，这句话就声明了一个名为"Adder"的Component

    def __init__(self):                     #这是一个"惯例"，请原封不动放在这里     
        super().__init__()                    #这也是一个"惯例"

        self.in1 = Input(UInt(1))           #这句话为Adder添加了一个input in1，位宽为1
                                            #等效于verilog中的"input [0:0] in1"
        self.in2 = Input(UInt(1))           #这句话为Adder添加了一个input in2，位宽为1
                                            #等效于verilog中的"input [0:0] in2"
        self.out = Output(UInt(2))          #这句话为Adder添加了一个output out，位宽为2
                                            #等效于verilog中的"output [1:0] out"
        
        self.out += self.in1 + self.in2     #这句话表达了out与in1/in2之间的逻辑关系
                                            #即表达了一个加法器，将in1和in2相加，其输出连接到out
                                            #在verilog中即为out赋值，out的值为in1+in2
                                            #等效为assign out = in1 + in2
                                            #请注意UHDL中"="和"+="的不同，UHDL不需要专门的声明语句，
                                            #在Component中直接用"="就可以创建一个元素，例如input、output
                                            #而"+="则用来完成元素之间的连接

inst_adder = Adder()                        #实例化模块
inst_adder.generate_verilog()               #生成verilog
```

上面这个例子示范了如何定义最基本的输入输出端口，并表达端口直接的逻辑关系。
下面的例子将会加入寄存器。

```
class AdderReg(Component):

    def __init__(self):
        super().__init__()

        self.clk   = Input(UInt(1))                     #这部分和上个例子一样进行了IO定义
        self.rst_n = Input(UInt(1))                     #不过多了clk和rst_n，即时钟和复位输入
        self.in1   = Input(UInt(1))
        self.in2   = Input(UInt(1))
        self.out   = Output(UInt(2))

        self.out_reg = Reg(UInt(2),self.clk,self.rst_n) #这句话定义了一个寄存器out_reg
                                                        #并将寄存器的clock连接为输入信号clk
                                                        #寄存器的reset连接为rst_n

        self.out_reg += self.in1 + self.in2             #与上个例子相似，
                                                        #这句话将寄存器的输入端连接到
                                                        #组合逻辑in1+in2的输出端

        self.out += self.out_reg                        #这句话将寄存器out_reg的输出端连接到out

inst_adder = AdderReg()                         #实例化模块
inst_adder.generate_verilog()                   #生成verilog
```

在上面的例子中就可以看出，UHDL和verilog表达电路的形式不同，UHDL建立的是一个电路的结构模型，而verilog建立的是行为模型。关于结构模型与行为模型的区别，以及UHDL为什么这么做，可以参考[行为模型与结构模型](https://github.com/YuunqiLiu/uhdl/wiki/BehaviorModel_and_StructuralModel)这一小节。

接下来，将会再有一个描述复用器电路的例子。

```
class Mux(Component):

    def __init__(self):
        super().__init__()
        
        self.in1 = Input(UInt(1))           #IO定义
        self.in2 = Input(UInt(1))
        self.sel = Input(UInt(1))
        self.out = Output(UInt(1))

        self.out += when(Equal(self.sel,UInt(1,0))).then(self.in1).otherwise(self.in2)

        #与上例类似，UHDL描述一个电路的方式是声明电路结构，
        #这里直接声明了out连接到一个mux的输出端
        #这句话与verilog中的
        # assign out = (sel==1'b0)?in1:in2 实现了一样的结构
        #在UHDL中判断语句的关键词为when/then/otherwise
        #多个when(x).then(x).when(x).then(x).otherwise同样是支持的

inst_adder = Mux()                              #实例化模块
inst_adder.generate_verilog()                   #生成verilog
```

与verilog类似，UHDL也有`when`和`Case`来完成选择电路。除了`when`以外，这个例子中还用到了`Equal`来构建一个比较器。

UHDL中对绝大部分电路的描述，都是通过使用对应的函数来完成。完整的函数表详见user guide。

## 充分利用python的特性

上一节中的例子从易用性的角度上看是没有什么实用价值的。因为用UHDL来描述比直接使用verilog来描述更臃肿，使用UHDL在易用性方面的价值在于能够利用python的绝大部分特性，来灵活地构建电路，这一节将会用几个例子来说明这件事。

下面是一个`Mux`的例子：

```

import math

class DynamicMux(Component):

    def __init__(self,CHANNEL_NUM = 4,DW= 32):
        super().__init__()

        if (CHANNEL_NUM*(CHANNEL_NUM-1) ==0 ):                      #对输入参数做检查
            raise Exception('log2(CHANNEL_NUM) is not an integer')  #如果通道数不为2的n次方则报错

        CH_LOG2 = int(math.log(CHANNEL_NUM,2))                      #计算内部参数

        for i in range(0,CHANNEL_NUM):                              #根据参数实例化同样数量的输入端口
            self.set('in%d' % i,Input(UInt(DW)))

        self.sel = Input(UInt(CH_LOG2))                             #根据参数实例化指定位宽的选择信号
        self.out = Output(UInt(DW))                                 #定义输出端口

        sel_circuit = EmptyWhen()                                   #声明一个选择电路

        for i in range(0,CHANNEL_NUM):                              #为选择电路定义不同的条件和结果
            sel_circuit.when(Equal(self.sel,UInt(CH_LOG2,i))).then(self.get('in%d' % i))

        sel_circuit.otherwise(UInt(DW,0))                           #定义选择电路的默认结果

        self.out += sel_circuit                                     #将选择电路的输出端接到端口out上

inst_dynamic_mux = DynamicMux()                                     例化模块
inst_dynamic_mux.generate_verilog()                                 #生成verilog

```

这段UHDL的代码生成的verilog为:

```
module DynamicMux (
	input      [31:0] in0,
	input      [31:0] in1,
	input      [31:0] in2,
	input      [31:0] in3,
	input      [1:0]  sel,
	output reg [31:0] out);

	always @(*) begin
	    if((sel == 2'b0)) out = in0;
	    else if((sel == 2'b1)) out = in1;
	    else if((sel == 2'b10)) out = in2;
	    else if((sel == 2'b11)) out = in3;
	end

endmodule
```

这个例子中，展示了UHDL的几个特点:

- 参数化的IO定义
    
    UHDL支持根据参数来决定是否定义一个IO，这个例子中使用参数决定了mux的输入端口数量。这在verilog中是不能直接做到的，需要用一些比较琐碎的方式绕过这个问题。

- python原生的参数处理

    UHDL用于定义电路的参数实际上就是python原生的变量，可以使用python支持的任何方式对参数进行计算、变换和检查。在`Demo`中会展示一些这个特点更为明显的例子，例如输入参数为一个*.xlsx配置文件的路径。一个Component会分析这个路径指向的配置文件并完成电路的生成。

- 参数化地控制`when`结构

    UHDL可以根据参数决定`when`结构的条件分支数量。这一点同样verilog无法完成，需要一些方式绕开。



