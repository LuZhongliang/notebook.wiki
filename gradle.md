[Gradle脚本基础全攻略](http://blog.csdn.net/yanbober/article/details/49314255)

* Installation
    ```groovy
    $ brew update && brew install gradle
    ```

* 用gradle 初始化项目(默认不创建目录)
    ```groovy
    $ gradle init
    ```

* 应用场景
    * 我想在打包完成后再copy一份文件  
    ```gradle war rename```
    
    ```groovy
    task rename{
      doLast {
          copy {
          from('build/libs')
          into('build/libs')
          include('app.war')
          rename('app.war','app-rename.war')
        }    
      }
    }
    ```