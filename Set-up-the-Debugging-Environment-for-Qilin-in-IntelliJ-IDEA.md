# Contents
- Pre-requisites
- Load as Gradle project
- Open Qilin's main class file
- Modify Run Configuration
- Debugging

## Step 1: Pre-requisites
- Install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
- Clone the QiLin repository
```bash
# git clone https://github.com/QilinPTA/Qilin.git
```

## Step 2: Load as a Gradle project
- `File` --> `Open` or `Projects` --> `Open`

![loadQilin](https://user-images.githubusercontent.com/50815290/159190242-24110f85-8081-4269-bf33-33926067207e.png)


- If you encounter any problem, you may wish to refer to [this link](https://www.jetbrains.com/help/idea/gradle.html).

## Step 3: Open Qilin's main class file
![qilinMain](https://user-images.githubusercontent.com/50815290/159190454-162d63ca-834e-4ac9-a2f1-7b53c034ad70.png)

## Step 4: Modify the run configuration

![IMG_20220321_102346](https://user-images.githubusercontent.com/85982085/159191464-b911904b-4467-417b-b761-96509a1d39b7.jpg)

Let us assume that you want to debug `xalan` (from [DaCapo2018](https://github.com/QilinPTA/benchmarks/tree/main/dacapo2018)) under a specific context-insensitive pointer analysis. So you will provide the following arguments in the configuration dialog:

```
-pae
-pe
-clinit=ONFLY
-lcs
-mh
-pta=insens
-apppath
/home/hedj/Work/QiLinOfficial/artifact/benchmarks/dacapo2018/xalan.jar
-libpath
/home/hedj/Work/QiLinOfficial/artifact/benchmarks/dacapo2018/xalan-deps/
-reflectionlog
/home/hedj/Work/QiLinOfficial/artifact/benchmarks/dacapo2018/xalan-refl.log
-jre=/home/hedj/Work/QiLinOfficial/artifact/benchmarks/JREs/jre1.8.0_312/
```

The configuration dialog looks like this:

![configDialog](https://user-images.githubusercontent.com/85982085/159191630-85620501-950e-415a-b35a-5c326bf1578a.png)

## Step 5: Debugging
Now, everything is done. Let us debug the benchmark by checking the program state at line 49.
- Make a breakpoint on line 49.
- Click the `Debug` button on the right-top toolbar (or press `Shift+F9`)

![debugState](https://user-images.githubusercontent.com/85982085/159192048-3f69253d-3e2e-434b-b329-0cd8c7cfcde2.png)


