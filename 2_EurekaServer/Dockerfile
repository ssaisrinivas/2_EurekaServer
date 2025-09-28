FROM eclipse-temurin:17-alpine
WORKDIR /2_EurekaServer
COPY target/*.jar 2_EurekaServer.jar
EXPOSE 8761
ENTRYPOINT ["java", "-jar", "2_EurekaServer.jar"]