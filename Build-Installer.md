# Windows

Build with Maven:

_mvn clean install_

Package into a Windows exe installer

_<path to jdk with javafx>\bin\jpackage.exe --input <path to maven build>/target/ --name SymphonieFx --main-jar SymphonieFxMaven-1.0-SNAPSHOT.jar --main-class ch.meng.symphoniefx.Main --win-menu --win-menu-group SymphonieFx_