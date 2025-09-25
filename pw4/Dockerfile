FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
    xauth \
    openjdk-17-jre \
    && rm -rf /var/lib/apt/lists/*

ENV DISPLAY=host.docker.internal:0

COPY Maze.jar .

CMD ["java", "-jar", "Maze.jar"]