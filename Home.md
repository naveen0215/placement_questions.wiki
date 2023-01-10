**Packages are not hirerchial in nature.**   

![import1 drawio](https://user-images.githubusercontent.com/113417083/210945059-8afa4751-cb48-4f38-92e6-afb4558a5b70.png)  

      Figure 1: General example for importing packages.
  
Let us assume the above example, in which the `pkg1` are included with 2 files. In similar way `pkg2` is imported with `pkg1` along with including 2 files and `pkg3` is imported with `pkg2`and includes two more files.  

Since `pkg1` is imported inside `pkg2`, all the files which are included in `pkg1` are visible and can be reused by the `pkg2`.   
In similar way `pkg2 `is imported in `pkg3`, hence all the files included in `pkg2`can be used by `pkg3` files. Since the `pkg1` is not imported within the `pkg3`, the files included within that `pkg1` are not available and cannot be reused by `pkg3`.  

Eventhough we have imported `pkg1`inside `pkg2`, and if we still try to import only `pkg2` and assume that `pkg1` can be internally imported by `pkg2`, that is a wrong assumption. Every time if we need to import any file we need to specify it explicitly. Importing one file just imports the files within it, but not the another import file within the program. By the above example it is very clear that `pkg3` can use only file3.txt and file4.txt as they are included files in `pkg2`and import `pkg1` was also existed within the `pkg2`but it didn't even executed as it as not been triggered.   


**IN UVMF:**  


In UVMF, for system level testbench generation there will be generation of 3 main hierarchical packages they are agent_pkg,sub_env_pkg and env_pkg. All the files included in agent_pkg are available for sub_env_pkg as it internally imports the agent_pkg and in similar way env_pkg imports sub_env_Pkg.   
   
 ![import2](https://user-images.githubusercontent.com/113417083/210991685-3e334279-e4f5-4d51-9276-58142ab8d666.jpg)

      Figure 2: Only sub_env_pkg is imported, agent_pkg files cannot be used in env_pkg as it has not been imported.
 

 Now if we try to compile and simulate the whole code we will get compile error as the files which are included in agent_pkg are not available to use at environment level because env_pkg as not imported the agent_pkg. Eventhough agent is hierarchically below the environment still it was not able to access the agent_pkg. By this, it is very clear that imports are not hierarchically usable, if we want to use any internal blocks files still we have to import that file and has to reuse. 



![import3](https://user-images.githubusercontent.com/113417083/210993648-86fb774f-f7a9-4445-8635-f1fb0e6ed00b.jpg)  

       Figure 3: agent_pkg and sub_env_pkg are imported in env_pkg for successful compilation.

* **NOTE:** ``For Successful compilation of generated system level code using UVMF, we have to import the agent packages in the system level environment yaml file. So that all the files from sub_env blocks and agent blocks are available and can be used by the top_env block.``      


## `ifndef and endif how it will work: 

` ifndef `is a macro which compiles during pre-comiplation phase, this is similar to (if!)`if NOT` condition if a particular macro is not defined then  `if NOT` condition becomes true and executes the statements below it. The meaning of `ifndef` is that, if a particular macro is defined earlier consider that for compiling and it also tells the simulator not to compile the same macro again, incase if it is not defined then the codes below this macros are defined and compiled.

* Example1: An example which uses `ifndef` macro to compile the set of statements (Different macros name given to different files).
             
     ``` 

   `include "class1.sv"       
   `include "class2.sv"  

   module display;
   extended_class_1 ex1_h;
   extended_class_2 ex2_h;
   initial begin
    ex1_h=new();
    ex2_h=new();
    ex1_h.display();
    ex2_h.display();
    end
    endmodule  

First file having macro name as MY_CLASS.  

      `ifndef MY_CLASS
      `define MY_CLASS

         class my_class;

          function void display();
             $display("Display from class");
          endfunction

        endclass

        class extended_class_1 extends my_class;

        function void display();
         $display("------------------------------");
         $display("Display from extended_class_1");
        endfunction
        endclass
     `endif  

Another file having macros with different name and here in our file it is MY_CLASS2.

        `ifndef MY_CLASS_2
        `define MY_CLASS_2

        `include "class1.sv"

        class extended_class_2 extends my_class;

            function void display();
               $display("-------------------------------");
                $display("Display from extended_class_2");
               $display("-------------------------------");
           endfunction
        endclass
          `endif

**OUTPUT:**  

![ifndef](https://user-images.githubusercontent.com/113417083/211516445-ba8a246c-5879-44a9-9d98-20f3785061b1.png)

     Figure 2: Simulates without any error, as the macros name were diffrent.  

**Example2:** Macros with same name does'nt compile both the files.  


   `include "class1.sv"       
   `include "class2.sv"  

   module display;
   extended_class_1 ex1_h;
   extended_class_2 ex2_h;
   initial begin
    ex1_h=new();
    ex2_h=new();
    ex1_h.display();
    ex2_h.display();
    end
    endmodule  

First file having macro name as MY_CLASS.  

      `ifndef MY_CLASS
      `define MY_CLASS

         class my_class;

          function void display();
             $display("Display from class");
          endfunction

        endclass

        class extended_class_1 extends my_class;

        function void display();
         $display("------------------------------");
         $display("Display from extended_class_1");
        endfunction
        endclass
     `endif  

Another file having macros with the same name and since this has already been compiled 

        `ifndef MY_CLASS
        `define MY_CLASS

        `include "class1.sv"

        class extended_class_2 extends my_class;

            function void display();
               $display("-------------------------------");
                $display("Display from extended_class_2");
               $display("-------------------------------");
           endfunction
         endclass
         `endif  


**OUTPUT:**
Error during compilation as two files have the same macro names. 

![ifndef1](https://user-images.githubusercontent.com/113417083/211523648-2bf82bfb-a5ab-462e-9546-02a3c27675d8.png)
