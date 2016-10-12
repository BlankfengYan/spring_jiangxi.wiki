Welcome to the Spring example wiki!

# Build
1. Install jdk8.
2. Install ([Gradle](https://gradle.org/)) and export the bin to the $PATH.
3. Build
`gradle build`
# Run with Tomcat
1. copy the build/libs/*.war to the webapps director of tomcat.
2. In the bin of tomcat.
`catalina.sh start`
# Debug the webapps with eclipse
1. generate the eclipse project.
`gradle eclipse`
1. open the project in eclipse.
2. configure the remote application debug.
