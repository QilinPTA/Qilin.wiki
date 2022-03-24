### Getting Started

We provide the following options for you to build Qilin from its source code:

<details>
<summary>(1) Build Qilin using gradle (tested on both Ubuntu and MacOS)</summary>
<pre>
sudo apt install -y openjdk-8-jdk-headless ##(If running on Ubuntu 20.04)
<code>
git clone https://github.com/QilinPTA/Qilin.git</br>
cd qilin/</br>
source ./run.sh</pre></code>
</details>

<details>
<summary>(2) Build Qilin using <a href="https://github.com/QiLinPTA/qilinpta.github.io/wiki/Try-Qilin-in-Docker">Docker</a> (Ubuntu OS)</summary>
<pre><code>docker pull hdjay2013/qilin:latest</br>
docker run -it hdjay2013/qilin:latest /bin/bash </br>
</code></pre> or
<pre><code>git clone https://github.com/QilinPTA/Qilin.git</br>
cd qilin</br>
docker build -t "qilin:latest" . ##(do not forget the dot here)</code></pre>
</details>

<details>
<summary>(3) Set up Qilin in <a href="https://www.jetbrains.com/idea/download/">IntelliJ IDEA</a> </summary> 
Following <a href="https://github.com/QilinPTA/qilinpta.github.io/wiki/Set-up-the-Debugging-Environment-for-Qilin-in-IntelliJ-IDEA"> here</a>
for setting up the debugging and develop environment for Qilin in IntelliJ-IDEA.
</details>

<details>
<summary>(4) Build Qilin via Windows Linux Subsystem (WSL)</summary>
<p>
  Follow Microsoft's guide on <a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10">how to install WSL</a>.<br/>
  Once WSL is installed, simply run the <code>wsl</code> command to enter wsl and use either (1) or (2) to build Qilin.<br/>
  <i>This has been tested with Windows v10.0.18363 + Ubuntu 20.04 LTS</i>
</p>
</details>

---

The above installation guide has been tested on OSX 10.10.3, Ubuntu 20.04, and Windows Linux Subsystem (WSL v10.0) but it should work on most Linux-based systems.
