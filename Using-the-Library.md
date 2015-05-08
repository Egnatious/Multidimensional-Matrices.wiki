I have no way of testing linking in programs other than Visual Studio. The library uses implicit linking, so if you know how to link a library implicitly in your compiler, you will be able to use the library. Alternatively you can just add the source code to your program and use the library that way.
<br />
<br />
Visual Studio:
<ol>
<li>Open the properties for the project implementing the library</li>
<li>Change the configuration being modified to "All Configurations"</li>
<li>Under VC++ Directories add the include and lib directories to the corresponding lists</li>
<li>Under C/C++->Code Generation->Runtime Library change the configuration to "Multi-threaded DLL"</li>
<li>Under Linker->Input->Additional Dependencies add "multiDimMatricies.lib" to the list</li>
<li>Copy multiDimMatricies.dll into the solution Debug and Release directories</li>
<li>Include "MatrixND.h" in your program and the library is now usable</li>
</ol>