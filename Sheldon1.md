# [Phase 1](#Phase_1)
# [Phase 2](#Phase_2)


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

### Continue this to find other numbers by re running the <phase_2> now with the passwords you found. That is 1 2 6 and other 3 numbers randomly as 4 5 6. Using i r at <+54> comparison each digit can be revealed. However the passphrase pattern can be identified after revealing one more.

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_12-36-35.png)
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_12-46-08.png)
![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_13-01-10.png)

### So the passphrase for phase_2 is **1 2 6 24 120 720**  

![](https://github.com/Shashied/bigbangtheory/blob/master/bigbang_SS/Phase_2/ans/Screenshot_2020-03-27_13-07-17.png)


          