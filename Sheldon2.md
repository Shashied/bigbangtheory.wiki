# [Yellow](#Yellow)   &nbsp;&nbsp;&nbsp;   [Green](#Green) &nbsp;&nbsp;&nbsp;      [Blue](#Blue)    &nbsp;&nbsp;&nbsp;  [Red](#Red)

### Just run ./sheldon2 
### Do a menu Selection (here it is yellow; which is 1) and then use  a random password 

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/sheldon2/Yellow/2.png)

### When the program runs it will explode since the password is incorrect

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/sheldon2/Yellow/explode.png)

### Then disass the main and sub functions called Yellow Green Blue Red can be seen

***

# Yellow
### Then disas the function Yellow. At the disass code it can be seen that several values has been compared all along the code.
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/sheldon2/Yellow/4.png)
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/sheldon2/Yellow/5.png)

### The multiple movzx eax, byte [0x804c2XX]  ensure that al has every char in your password. If a single char doesn’t match

### So converting all these 0x values at cmp to ASCII will give up the password. Which is  _84371065_ .

### Now when the password is used the yellow option at the selection menu will display in gray color
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/sheldon2/Yellow/7.png)


***

# Green

 
