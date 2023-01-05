**Packages are not hirerchial in nature.** 

Let us assume the above example, in which the `pkg1` are included with 2 files. In similar way `pkg2` is imported with `pkg1` along with including 2 files and `pkg3` is imported with `pkg2`and includes two more files.  

Since `pkg1` is imported inside `pkg2`, all the files which are included in `pkg1` are visible and can be reused by the `pkg2`.   
In similar way `pkg2 `is imported in `pkg3`, hence all the files included in `pkg2`can be used by `pkg3` files. Since the `pkg1` is not imported within the `pkg3`, the files included within that `pkg1` are not available and cannot be reused by `pkg3`.  

Eventhough we have imported `pkg1`inside `pkg2`, and if we still try to import only `pkg2` and assume that `pkg1` can be internally imported by `pkg2`, that is a wrong assumption. Every time if we need to import any file we need to specify it explicitly. Importing one file just imports the files within it, but not the another import file within the program. By the above example it is very clear that `pkg3` can use only file3.txt and file4.txt as they are included files in `pkg2`and import `pkg1` was also existed within the `pkg2`but it didn't even executed as it as not been triggered.   


**IN UVMF:**
