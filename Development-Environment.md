D2Refine Development Environment Setup
--------------------------------------
NOTE:  *If you need help during setting up your development environment, please send an email to - [Deepak Sharma](mailto:sharma.deepak2@mayo.edu)*  

1. Follow the OpenRefine Setup instructions in [Developer's Guide](https://github.com/OpenRefine/OpenRefine/wiki/Developers-Guide).
2. Go to OpenRefine Project's (in IDE of your choice) "extensions" folder and check out D2Refine Project:  
```
    git clone https://github.com/caCDE-QA/D2Refine.git
```
3. Edit OpenRefine's Ant build.xml file for D2Refine:
```
<target name="build">

      ...

    <ant dir="D2refine/" target="build" />
  </target>

  <target name="clean">

        ...

      <ant dir="D2refine/" target="clean" />
    </target>
```
This will make sure the D2Refine extension is included in the build.

4. Edit Run/Debug Configurations (of your favorite IDE) as follows by appending value of "butterfly.modules.path" with "${resource_loc:/OpenRefine/extensions/D2Refine}”. This will make sure that D2Refine extension is loaded when executed during run/debug.
