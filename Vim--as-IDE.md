1. Syntax highlighting
:syntax on

![image](https://user-images.githubusercontent.com/43179688/189396342-30395ca6-1963-41c2-96bd-cc95fa85e1da.png)

:syntax off

![image](https://user-images.githubusercontent.com/43179688/189396409-4e684b5a-d669-4783-ab38-ad37616cf8d2.png)

2. Smart indentation

: set autoindent 
: set smartindent

*In addition to this you can use below command to auto-indent C code −
: set cindent

3. Bounce
If you are using programming language which uses curly braces to combine multiple statements then % key will be your friend. This key will jump between start and end of curly braces quickly.

For instance, you are at line 11 and execute % command then it will move cursor the line 4. Below image shows this −

![image](https://user-images.githubusercontent.com/43179688/189397022-76af7faf-d7c1-41e2-9bb4-b524c3a8ac08.png)


4. Execute shell commands: 
:!<command>

ex:
:!pwd

![image](https://user-images.githubusercontent.com/43179688/189397714-d33ab986-255c-4b71-b665-272284b93ac0.png)


However, if you want to multiple shell commands then execute following command −
:shell


