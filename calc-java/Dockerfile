FROM openjdk:alpine

LABEL version = "1.0.1"

WORKDIR /javadir/calc

COPY . /javadir/calc

RUN javac calc.java

CMD ["java", "calc"]
