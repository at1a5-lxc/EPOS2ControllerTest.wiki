
Author：At1a5
Maxon的电机是第一次使用，这个是高档货，一个电机加控制器的费用够得上我一年的生活费了都。操作起来也比较复杂，目前国内论坛以及国外技术论坛上不怎么容易找到类似的入门文档，特在此记录下自己debug这个电机的心路历程，写下一些调试经验供后人参考。
所有的maxon电机以及控制器的详细资料都可以在官网下载到，这里我们需要参阅的主要文件有如下这些。

其中CableStartingSet是关于EPOS控制器的输入接口的标准描述，如果你买回来了电机控制器却没有买配套的接头（比如我拿到手的电机控制器就是没有任何电线接头的），那么你就需要去淘宝上买这些专用接头，这些接头的代号都可以从这个pdf里面找到，如
![jj](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/KYkkD*203Ta19UcYE8v3ZrILzKJCcMW*5.dnpCtQovE!/o/dOEAAAAAAAAA&ek=1&kp=1&pt=0&bo=CAGAAAgBgAADACU!&su=1141299521&sce=0-12-12&rf=2-9)
![p2](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/G1J*DoaDPX8GqfV8h7ruQsUZbX25jw1XduWKU0Kv*dI!/o/dIsBAAAAAAAA&ek=1&kp=1&pt=0&bo=jwPpAI8D6QADACU!&su=1262785489&sce=0-12-12&rf=2-9)

上面这个就是CAN总线接口，注意关键字 430-25-0400和 43030-xxxx，这两个是接口的代号，在淘宝上找到Molex接口专卖店，然后搜索对应的代号就能够找到所需要买到的接口。

 

在你开始动手测试电机和控制器之前，最好先把GettingStarted这个pdf先看完，这个比较简短，叙述了一些注意点，其中电源电压注意是11-77v直流电。如果电压过低控制器无法工作。我测试时候的使用的电压是12v。要让电机转起来有一个最小接线要求，就是你需要连接至少那么多数量的电机和控制器的连线，才能够让电机工作。

![p3](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/2WBt4sKHeF2Ox.7506PDRZWZg2NE3Guboc9J.7RhPtE!/o/dG4AAAAAAAAA&ek=1&kp=1&pt=0&bo=TwJ9AU8CfQEDACU!&su=1146931953&sce=0-12-12&rf=2-9)

如上图所示，你需要连接J1（电源输入），J2（电机输出），J3（霍尔传感器），J4（Encoder），J9（USB）。以上是使用电脑调试的时候的最小连线。

 

连线接好之后，安装调试软件EPOS Studio，目前的版本是2.1 。该软件能够进行电机参数设置，查看电机运行时候各种参数，以及测试读写寄存器等等。界面如下。


![p5](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/eOj3yxoYNz0eCWCPEKs1tNHY4yAfq.G1KjHjiwOQzgA!/o/dOEAAAAAAAAA&ek=1&kp=1&pt=0&bo=swSAAlYF1wIDAJY!&su=1135881745&sce=0-12-12&rf=2-9)


软件的具体使用方式参看GettingStarted那个pdf，其中有安装以及调参的介绍，这里不赘述。

 

就我个人的理解，这个电机控制器主要是以多个mode的形式进行运行，分别有ProfilePositon Mode,Homing Mode,Position Mode,Velocity Mode,Current Mode.....等等数十种mode，如果想要让电机工作在不同情况下，那么选择不同的mode，我比较喜欢使用Velocity Mode，速度模式，也就是外界给控制器一个速度值，控制器控制电机维持转动到那个值附近，这个速度值可以为正或者负，符号表示旋转方向。速度绝对值的上限是由Max Profile Velocity寄存器控制，设置这个寄存器内部的数值就能够调整速度绝对值上限，该寄存器内的数字是unsigned的。想要调整速度，就需要向Velocity ModeSettingValue寄存器内输入对应的速度值，该寄存器内的数值是signed的，大小为32位。

在电脑上测试速度模式的各种响应，可以在EPOS studio中选择“Tools”中的“Velocity Mode”，然后在操作窗口中进行数值设置和查看。如果电机控制器的接线和电源输入正确，同时控制器也用USB线连接到了电脑上，并且成功安装了驱动（官网下载），那么此时应该能够看到
![p6](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/94IMYLqxtzlnVugX2ns84Cw9pCRSXirGYmOIzhqiMsg!/o/dHEBAAAAAAAA&ek=1&kp=1&pt=0&bo=VwE8AFcBPAADACU!&su=152572625&sce=0-12-12&rf=2-9)
显示为disabled，同时能够看到电机控制器上的绿色led在一闪一闪的，此时差不多是待机状态。如果此时LEd是红色的，那么说明出现了错误，具体原因查看软件中跳出来的error提示。在速度模式窗口下，点击
![p7](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/IHV4FJUKHsdalNDer9hefcmbyVqU4.uLz4FOP5nfAZE!/o/dG8BAAAAAAAA&ek=1&kp=1&pt=0&bo=GgE7ABoBOwADACU!&su=199537057&sce=0-12-12&rf=2-9)

，然后就设置了模式为速度模式。之后再点击disabled，

![sd](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/fVIIze26VFr2alajJnibc6awvEMKzhhesFx4OrbXODs!/o/dG8BAAAAAAAA&ek=1&kp=1&pt=0&bo=*ABTAPwAUwADACU!&su=160873361&sce=0-12-12&rf=2-9)

会变成enabled，

![23w](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/TNhTOjHJlhqVEekeK0v6FzyRF8PSadG9jt1yHvMHza0!/o/dHYBAAAAAAAA&ek=1&kp=1&pt=0&bo=EQFMABEBTAADACU!&su=1200371857&sce=0-12-12&rf=2-9)

然后在Setting Value中输入对应的转速

![sda](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/hH2Nnb5YyCMCJV9myCoPCFCdBidD*fd4W0UyhEVDb00!/o/dHEBAAAAAAAA&ek=1&kp=1&pt=0&bo=GgFEABoBRAADACU!&su=1260658721&sce=0-12-12&rf=2-9)

![wed](http://r.photo.store.qq.com/psb?/84b71128-9a12-4e40-a858-4077c9707297/Uw4tVUwO3JbtPu4RdGexHZdbxP9fbn0QhbLT9UUe6SA!/o/dOAAAAAAAAAA&ek=1&kp=1&pt=0&bo=9wBMAPcATAADACU!&su=1178330529&sce=0-12-12&rf=2-9)
同时检查右侧的最大转速设置是否合理，所有确定无误之后点击Apply Setting Value



以上差不多是一个最简单的调试过程。

其他调试过程要用到的主要工具是tools工具栏中的Object Dictionary，这个功能是能够实时查看和修改所有的内部寄存器数值。RW是可修改的寄存器，RO是只读寄存器。

每个寄存器的功能参看Firmware Specification那个pdf 。

通过电脑控制电机转起来是第一步，接下来重要的就是掌握如何通过单片机系统来复原这个过程。EPOS与外界的通讯手段一共有三种，分别是RS232，USB，CAN。三种不同的协议。

电脑调试使用的是USB协议。工业控制一般是使用CAN总线，像我们这种又懒又笨的技术宅，最适合的当然是RS232串口。

只不过不方便的地方在于这个RS232和常见的TTL串口不一样，主要是输出和输入电压不匹配，需要用Max232芯片做一下电平匹配，具体做法请Google。

接下来是介绍一下通过RS232发送控制命令给EPOS的详细内容。

如果对于EPOS的需求主要是控制速度参量，那么接下来介绍的这些内容应该已经足够了，如果是需要做position控制，或者current控制，那么步骤也比较相似。

 

首先详细介绍一下速度模式下几个重要的寄存器。EPOS上面的寄存器的地址是分两个部分的，分别是Index和SubIndex，前面一个是大类，后面一个是细分的小类地址。

 

0x6060-00寄存器（也即index是0x6060，subindex是0x00）是mode寄存器，EPOS启动之后需要先设置选用那种控制模式，这里写入0xFE就表示使用VelocityMode。

 

0x607F-00寄存器是存储最大速度绝对值的，大小为32位，我设置的是0xA8 0x61，也就是十进制的25000，物理单位是rpm/s。

 

0x60C5-00寄存器是存储最大加速度的，大小为32位，我设置的是0xFF 0xFF 0xFF 0xFF。

以上三个寄存器在开机启动的时候设置一次就可以了，其余时间内不需要变动。

 

接下来比较重要的是enable控制器，我花了很久测试才发现要让EPOS启动，必须给0x6040-00寄存器先写入0x00 0x06,然后写入0x00 0x0F之后才能够enable控制器。

 

在EPOS成功enable之后设置一下电机速度值，就能够让电机转起来，电机转速的寄存器是0x206B-00，此处是32位有符号数，例如我输入，0x00 0x00 0x03 0xE8,他就会以1000rpm/s的速度正转，输入0xFF 0XFF 0XFC 0X18，就会以1000rpm/s的速度反转。

 

在单片机正式通过串口写入EPOS的过程中，通信是以Opcode+Length+Data+Crc的数据流发送过去的。

写寄存器的opcode是0x11,

如果我给速度寄存器写0x00 0x00 0x03 0xE8，那么整个数据流如下：

0x11 0X04 0X6B 0X20 0X00 0X1F 0XE8 0X03 0X00 0X00 0x7E 0xDB，

其中0x11是opcode，0x04是写入寄存器的数据长度，0X6B 0X20 0X00 是寄存器的地址0x206B-00，0x1F我猜是分隔符，0XE8 0X03 0X00 0X00是速度0x03E8,0x7E 0xDB是Crc校验码0xDB7E。

 

如果不出错，返回的数据格式是：

0x00 0x02 0x00 0x00 0x00 0x00 0x40 0x8B,

其中0x00是opcode，0x02是返回的数据长度，0X00 0X00 0X00 0x00 是error code,0x40 0x8B是Crc校验码0x8B40。

 

以上需要注意的是数据发送的时候，低位的Byte在前，高位的在后。

 
