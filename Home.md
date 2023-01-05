**Packages are not hirerchial in nature.** 

Let us assume the above example, in which the package1 are included with 2 files. In similar way package2 is imported with package1 along with including 2 files and package3 is imported with package2 and includes two more files.  

Since package1 is imported inside package2, all the files which are included in package1 are visible and can be reused by the package2.   
In similar way package2 is imported in package3, hence all the files included in package2 can be used by package3 files. Since the package1 is not imported within the package3, the files included within that package1 are not available and cannot be reused by package3.  

Eventhough we have imported package1 inside package2, and if we still try to import only package2 and assume that package1 can be internally imported by package2, that is a wrong assumption. Every time if we need to import any file we need to specify it explicitly. Importing one file just imports the files within it, but not the another import file within the program. By the above example it is very clear that package3 can use only file3.txt and file4.txt as they are included files in package2 and import package1 was also existed within the package2 but it didn't even executed as it as not been triggered.   


IN UVMF:
