# Welcome to the keepassj wiki!

# How to install:
This project is build with sbt, you can create an eclipse project out if it with this simple steps
1. Download and install sbt from [sbt site](http://www.scala-sbt.org/index.html)
2. Add to keepassj/project/plugins.sbt the next line to allow you to create the eclipse project:
`addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "2.5.0")`
3. If you are using windows then check "path" system variable because the installer adds the wrong path to sbt (in my case "C:\Program Files (x86)\sbt\\bin", with two backslashes)
4. Open CMD, cd to keepassj folder and type 
`sbt`
This will download and install sbteclipse plugin and dependencies
5. Type
`eclipse`

After that you should have an eclipse-ready project, go to eclipse, import an general project and happy coding :D