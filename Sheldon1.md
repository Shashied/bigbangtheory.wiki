# [Phase 1](#Phase_1)
# [Phase 2](#Phase_2)
# [Phase 3](#Phase_3)
# [Phase 4](#Phase_4)
***


### First just try to run sheldon1 with a random password. BOOM Exploded!!!!
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_1/Phase1_Screenshot_2020-03-27_08-54-52.png)

### Disassemble the main
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_1/Phase_1Screenshot_2020-03-27_08-58-19.png)

### When going down further in the main six phases can be seen
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_1/phase1_Screenshot_2020-03-27_08-59-13.png)

# Phase_1
  ### set a break at Phase_1 and execute instructions one by one using ni command.
 ### In Phase_1 a string is entered, checked whether it is equal to  0x80497c0, and if it is, the program exits.
  ### printing 0x80497c0 give the answer.
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_1/phase_1Screenshot_2020-03-27_09-00-20.png)

### Phase_1 Done
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_1/phase1Screenshot_2020-03-27_09-02-36.png)
***

# Phase_2
### set a break at phase_2 and run the sheldon1 with the  password obtained at phase_1
### Enter a random password for phase_2 case.(A six numbered password was used 1-6 since there is function called
### read-six-numbers)

### Disass phase_2 by adding a break point
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/Screenshot_2020-03-27_09-11-23.png)
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/Screenshot_2020-03-27_09-15-48.png)

### Next use _ni _ and _disass_ to check how function executes step by step
### At <+54> there is a comparison with the eax value.But before that there is a comparison at <+27> with 1. So the first number is obviously 1.
### Since the first number is correct loop will execute again. Here move up to the <+54> compare statement and Once arriving at the comparison statement,  the i r command  can be used to see the contents of the registers. eax, which is the register to which the value is being compared, is equal to 2. The second integer should be 2.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_12-53-46.png)

### Since the second one is also correct, loop goes on. Once it move up to the compare statement at <+54> use i r command to check up the registry values.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_12-36-35.png)

### The entered password for Phase_2 was 1 2 3 4 5 6 . However here eax value displays as 6 and we have entered 3.If the ni is executed it will call the <explode_bomb> function. This indicates 3 is not the answer and since eax value indicates 6 before the explosion it is the answer for the 3rd digit.

### Continue this to find other numbers by re running the <phase_2> now with the passwords you found. That is 1 2 6 and 
***
other 3 numbers randomly as 4 5 6. Using i r at <+54> comparison each digit can be revealed. However the passphrase pattern can be identified after revealing one more.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_12-36-35.png)
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_12-46-08.png)
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_13-01-10.png)

### So the passphrase for phase_2 is **1 2 6 24 120 720**  

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_13-07-17.png)


***

# Phase_3

### Just like in the [Phase 2](#Phase_2) create a break point at phase_3, run the sheldon1 using the passwords obtain at phase 1 and phase 2. Then disass the phase_4.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/phase_3/Screenshot_2020-03-27_14-14-29.png)

###  gdb command x/s [memory-address] at +25 reveal the type of input its requesting

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/phase_3/Screenshot_2020-03-27_13-44-50.png)

### So its an integer|a character|an integer
### So start the phase_4 with a random password that contain a number,a letter, a number again and use ni commands to run the program step by step. Used password here is 1 c 3. Since the bomb doesn't explode for 1. The first value is definitely 1. 
### When the line execution goes on there is a comparison for HEX value of d6 is being compared with an integer and if it is not equal its going to explode. So the second %d value should be the decimal value of HEX d6 which is _214_ .


![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/phase_3/Screenshot_2020-03-27_14-13-42.png)
 
### At line <+247> the bl is being compared. At the moment of being compared, the value of bl is HEX 62 which is the ASCII Char equivalent to _b_ . So Char value is b.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/phase_3/Screenshot_2020-03-27_14-17-13.png)

### Phase_3 passphrase is 1 b 214

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/phase_3/Screenshot_2020-03-27_14-26-00.png)


***

# Phase_4

### Same as the previous ones, start off with a break at <phase_4>. Then disassing and using ni command to execute one by one.
### Print the memory address at <+16> before the scanf call which will give up the input data type. Which is %d at this occasion. So the passphrase is an integer.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_4/Screenshot_2020-03-28_03-32-06.png)

### And since it is being compared to Hex 37 which is the decimal equivalent to 55 and here since 1 or 0 is not equal to 55 the bomb explodes.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_4/skip%20for%201%20and%200.png) 

### This means what ever we enter should move into func4 and it should be outputted as 55 for the bomb not to be exploded.

### So what happens in func4 
### when 0 or 1 were used for the pass phrase it moves to func4 and skips recursion. When a number greater than 1  it recurses.
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_4/Screenshot_2020-03-28_06-23-24.png)

 










          