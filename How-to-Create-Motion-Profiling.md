**Steps**
1) Go to desktop
2) Open Java Eclipse
3) Go to path generator file and right click 
4) Go to run as tab, open as Java Application
5) Change time step to 0.01(seconds)
6) Change wheel base to 1.9625(feet)
7) Add value on x axis and y axis
8) Add angle
9) click on add point to create them(to modify, right click, modify, update)
10) Generate path (it'll appear)
11) check velocity (make sure velocity for left and right sides don't have extreme rises or drops)
12) after velocity is good, adjust until velocity path is up to par 
13) give file a name 
14) browse, then put file into destination folder(normally desktop)
15) save
16) create new folder with same name as previous file 
17) use Snipping Tool to screenshot the program, go to file, save into folder with files that were just generated)
18) repeat step 17 to screenshot path 
19) open either left or right CSV file(not left or right details)
20) scroll all the way to bottom to find how many points there are
21) insert new row above first point, in first column, insert how many points there were
22) save to file name (replace and remove features if asked)
23) open FileZilla, type "roborio-253-frc.local" into host 
24) click Quickconnect if robot is connected
25) open paths folder 
26) transfer left and right files into paths folder
27) open Eclipse 
28) open code2018, go to src, then ProfileLib, copy a code segment, put into one of the files, put file name in two strings given (left and right)
29) Click code2018
30) go to run as, run as Java Deploy
31) if two paths are symmetrical, copy code segment you want to reverse, switch left and right sides
32) Done! 

**important things to remember**

width of robot = 2.83 feet,

x value for all three starting points are 1.53,

angle is always 0 unless want to turn robot,

center starting position point is (1.53,13.085),

left starting position point is (1.53,23.085),

right starting position point is (1.53,3.915),

front of switch left position is (10.22,18),

front of switch right position is (10.22,9),

increasing jerk increases time 