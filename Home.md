Welcome to the Programming in C wiki!

# Software tools for C Programming

* [WINDOWS OS](Windows_Setup.md)
* [LINUX OS](Linux_Setup.md)

## Verification of Software setup
### Visual studio code setup
##### Compile and run C programs
```
    #inlcude "stdio.h"
    int main()
    {
        printf("Hello world!");
        return 0;
    }
```
* Compile the program(from IDE or command line in Linux) and get the below output
```
    Hello world!
```
##### Cloning repositories from Visual Studio code
* Add the above file created to the github repository from Visual studio code.
* Create a README.md file to describe about your project.
* Add a commit message and add to the repository.
* Push the code to the github repository.
* Verify that the code and the README.md file are added to the Github repository
* Step by Step guide - [Setup, clone, push and pull from github repo through VS Code](https://www.youtube.com/watch?v=Fk12ELJ9Bww)

## Source Code Management
* [Git on VS Code](Git-Setup-on-VS-Code.md)

## C-Tutor
* Visualization tool for programs- [Example](http://www.pythontutor.com/visualize.html#code=%23include%20%22stdio.h%22%0A%23include%20%22time.h%22%0A%0A%23define%20ARRAY_SIZE%20%20%20%20%2810%29%0A/*%20Two%20methods%20to%20access%20the%20array%20values%20*/%0A%23define%20INDEX_BASED%20%20%20%281%29%0A%23define%20POINTER_BASED%20%282%29%0A%0A/*%20Change%20this%20to%20above%20options%20to%20change%20the%20method%20of%20access%20*/%0A%23define%20ARRAY_ACCESS_METHOD%20%28POINTER_BASED%29%0A%0A/**%0A%20*%20Function%20to%20find%20Minimum%20value%20in%20unsigned%20integer%20array%0A%20*%20Param1%20-%20Pointer%20to%20unsigned%20integer%20Array%0A%20*%20Param2%20-%20Size%20of%20the%20Array%0A%20*%20Return%20-%20-1%20if%20the%20Array%20pointer%20is%20NULL,%20minimum%20value%20otherwise%0A%20*/%0Aint%20min_value_in_array%28const%20unsigned%20int%20*ptr_arr,%20const%20size_t%20arr_size%29%0A%7B%0A%20%20/*%20If%20array%20is%20not%20pointing%20to%20anything,%20return%20a%20error%20*/%0A%20%20if%28NULL%20%3D%3D%20ptr_arr%29%0A%20%20%20%20return%20-1%3B%0A%20%0A%20%20/*%20Initialize%20the%20minimum%20value%20with%20the%20first%20value%20in%20array%20*/%20%0A%20%20unsigned%20int%20min_val%20%3D%20ptr_arr%5B0%5D%3B%0A%20%20%0A%20%20/*%20Loop%20through%20the%20array%20till%20the%20minimum%20value%20is%20found%20*/%20%0A%20%20for%28unsigned%20int%20index%20%3D%200%3B%20index%20%3C%20arr_size%3B%20%2B%2Bindex%29%0A%20%20%7B%0A%20%20%20%20/*%20Index%20based%20accesing%20*/%0A%20%20%20%20%23if%20%28ARRAY_ACCESS_METHOD%20%3D%3D%20INDEX_BASED%29%0A%20%20%20%20%20%20if%28ptr_arr%5Bindex%5D%20%3C%20min_val%29%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20min_val%20%3D%20ptr_arr%5Bindex%5D%3B%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%23else%0A%20%20%20%20/*%20Pointer%20based%20accesing%20*/%0A%20%20%20%20%20%20if%28*ptr_arr%3C%20min_val%29%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20min_val%20%3D%20*ptr_arr%3B%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20ptr_arr%2B%2B%3B%0A%20%20%20%20%23endif%0A%20%20%7D%0A%20%20%0A%20%20return%20min_val%3B%0A%7D%0A%0Aint%20main%28%29%20%7B%0A%0A%20%20/*%20Test%20the%20function%20with%20Known%20data%20*/%0A%20%20unsigned%20int%20arr1%5BARRAY_SIZE%5D%20%3D%20%7B107,350,125,104,156,650,47,80,49,707%7D%3B%0A%20%20printf%28%22Minimum%20in%20Array%20%3D%20%25d%22,min_value_in_array%28arr1,%20ARRAY_SIZE%29%29%3B%0A%20%20%0A%20%20/*%20Test%20the%20function%20with%20random%20data%20*/%0A%20%20unsigned%20int%20arr2%5BARRAY_SIZE%5D%20%3D%20%7B%7D%3B%0A%20%20/*%20Seed%20value%20for%20Random%20number%20generator%20*/%0A%20%20srand%28time%280%29%29%3B%0A%20%20/*%20Fill%20the%20array%20with%20random%20values%20*/%0A%20%20for%28unsigned%20int%20index%20%3D%200%3B%20index%20%3CARRAY_SIZE%3B%20index%2B%2B%29%0A%20%20%7B%0A%20%20%20%20/*%20Fill%20data%20values%20which%20are%20below%201000%20*/%0A%20%20%20%20arr2%5Bindex%5D%20%3D%20random%28%29%251000%3B%0A%20%20%7D%0A%20%20printf%28%22Minimum%20in%20Array%20%3D%20%25d%22,min_value_in_array%28arr2,%20ARRAY_SIZE%29%29%3B%0A%20%20%0A%20%20return%200%3B%0A%7D&cumulative=false&curInstr=0&heapPrimitives=nevernest&mode=display&origin=opt-frontend.js&py=c&rawInputLstJSON=%5B%5D&textReferences=false)