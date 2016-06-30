两周前。
当我用EPOS Studio一路顺畅无阻地调试Maxon电机的时候我以为我对于Maxon电机控制器已经掌握透彻了，移植到单片机上应该是分分钟的事情。但是实际情况却是每次通信周期结束之后得到的都是大写的”F“-----failed。。。。。。当时稍微想了一下应该是crc校验码的问题。
这里稍微描述一下RS232协议下Maxon电机控制器的写寄存器通信过程：
            单片机                                 RS232                                    EPOS2
        发送opcode                            ==========》

                                                    《==========                回复‘O'或者‘F'（前者表示成功，可以继续通信，后者表示失败，终止通信）

    发送data区域的length-1            ==========》

发送data区域，一个uint16_t数据
 低byte在前，高byte在后              ==========》

发送crc校验码，crc-ccitt模式         -----------》

                                                    《==========                    回复‘O'或者‘F'（前者表示成功，通信结束，后者表示失败，终止通信）

那么我失败的原因在哪儿？
1.首先是官方给的datasheet中一会儿说传送len-1，一会而说传送len。所以这是第一个错误点。实际上的套路是USB模式下发送len，RS232模式下发送len-1
2.接下来的错误点在于CRC校验码。我直接将EPOS studio上生成的crc码放到测试代码中写进EPOS控制器，传回来的总是F，这说明要么是官方的校验码计算错误了，要么是我传送过程中有错误。但是实际上我和官方都没有错，主要是因为官方的校验码是在len的基础上计算出来的，而我需要len-1的基础上计算出来。

如果想要解决问题，那么必经之路就是获得正确的CRC校验码。
然后前后Google了十几篇文章，github上也找了各种代码，同一个input能够出来n个不同的结果，然后一个都不正确。
其实不是说他们的代码或者原理不对，而是说crc的标准有好几套。
官方文档只是说了CRC-CCitt模式，但是实际上，这个模式下还有个init code是未定的，官方并没写出是什么。
最后的过程就变成了寻找0x0000-0xffff之间所有的可能的init code。
在寻找的过程中无意发现了原来自己一直拿着校验用的案例输出是错误的，这里又要怪官方文档了，
![ww](http://b228.photo.store.qq.com/psb?/f4ed7b6f-4a0f-475f-95f4-fe336c4fa84c/RKj2yMvb9Tfd*Al7tqNbOqibNE1ZW3LRyaKoYc7HdT8!/b/dOQAAAAAAAAA&ek=1&kp=1&pt=0&bo=FAKVAAAAAAAFAKA!&su=0228071649&sce=0-12-12&rf=2-9)
其中把len和opcode的位置写反了。
几经周折，各种bug挣扎，终于最后搞定。
下面贴出crc的代码：
uint16_t CRC_XModem(byte bytes[],int lengths){  
           uint16_t crc = 0x00;          // initial value  
           uint16_t polynomial = 0x1021;
           for (int index = 0 ; index< lengths; index++) {  
               byte b = bytes[index];
               for (int i = 0; i < 8; i++) {  
                   boolean bits = ((b   >> (7-i) & 1) == 1);  
                   boolean c15 = ((crc >> 15    & 1) == 1);  
                   crc <<= 1;  
                   if (c15 ^ bits) crc ^= polynomial;  
                }  
           }  
           crc &= 0xffff;  
           return crc;     
    }  

以及写寄存器的代码：
 char data=0x00;
//word sendData[5]={0x1104,0x6B20,0x001F,0xE803,0x0000};
word sendData[2]={0x0000,0x0000};
word calCrc(word* pDataArray, word numberOfwords)
{
word shifter, c;
word carry;
word CRC = 0;
//Calculate pDataArray word by word
while(numberOfwords--)
{
shifter = 0x8000;
c = *pDataArray++;
do
{
//Initialize BitX to Bit15
//Copy next Dataword to c
carry = CRC & 0x8000;
CRC <<= 1;
if(c & shifter) CRC++;
if(carry) CRC ^= 0x1021;
shifter >>= 1;
//Check if Bit15 of CRC is set
//CRC = CRC * 2
//CRC = CRC + 1, if BitX is set in c
//CRC = CRC XOR G(x), if carry is true
//Set BitX to next lower Bit, shifter = shifter/2
} while(shifter);
}
return CRC;
}


void setup() {
  // put your setup code here, to run once:
Serial.begin(115200);
Serial1.begin(115200);
while(Serial.available()!=0)
char tempdata=Serial.read();

word crcResult=calCrc(sendData,2);
//word crcResult=0xabcd;
char crcHigh=crcResult>>8;
char crcLow=crcResult;


while(Serial.available()==0);
Serial.println("Begin!");
delay(500);

Serial1.write(0x11);//send opcode 
while(Serial1.available()==0);//wait for  response
Serial.print("Send 0x11,Recv:");
while(Serial1.available()!=0)
{
  data=Serial1.read();
  delay(1);
  Serial.print(data);//print return code
  Serial.print(",");
}
Serial.println();
if(data=='O')//Response correct,send other data
{
  Serial.println("Response correct,continue!\nSend data");

  
  Serial1.write(0x03);
  Serial1.write(0x6b);
  Serial1.write(0x20);
  Serial1.write(0x00);  
  Serial1.write(0x1f);
  Serial1.write(0xe8);
  Serial1.write(0x03);
  Serial1.write(0x00);
  Serial1.write(0x00);
  Serial1.write(0x01);
  Serial1.write(0x18);
  


  Serial.println("Finish sending other data now wait for response...");
  long int timenow=millis();
  while(Serial1.available()==0)
  {

  }
  //wait for another respnse
  Serial.print("Receive data:");
  while(Serial1.available()!=0)
  {
    Serial.print((char)Serial1.read());
    Serial.print(',');
    delay(1);
  }
  Serial.println();
  
}
else
{
  Serial.print("First response is not okay");
}


}

void loop() {
  // put your main code here, to run repeatedly:
Serial.println("Here we are in loop,keep listening");
while(1)
{
  if(Serial1.available()!=0)
  {
    Serial.print(Serial1.read(),HEX);
    Serial.print(",");
  }
  
}

}


so，flag立住了。 
 