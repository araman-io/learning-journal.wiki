Intellij's integration with wsl isnt spot on. It has improved with EAP 2022.1 but still there is some way to go. The struggle is especially when you change a pom.file. In those cases it will be a better option to either
* use mvn and generate the idea files `mvn idea:idea`
* or reload the pom.xml through the following keys

![image](https://user-images.githubusercontent.com/8291926/154748377-fd94ae4c-e608-4b38-8e86-5156b8e1ffc0.png)
