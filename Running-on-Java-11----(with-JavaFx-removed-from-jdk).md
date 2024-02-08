**You use a java release which has javafx integreated already like**

https://www.azul.com

**The following VM Options need to be added with later java versions which no longer have javafx include**

--module-path "pathtojavafx"\javafx17\lib --add-modules=javafx.controls,javafx.fxml