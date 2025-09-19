#Write a Makefile that compiles a simple program using multiple source files.
#Include rules for cleaning up compiled files (e.g., make clean).

CC = gcc
CFLAGS = -c
OBJECTS = main.o isEven.o isOdd.o

all: prog

prog: $(OBJECTS)
	$(CC) $(OBJECTS) -o main

%.o: %.c
	$(CC) $(CFLAGS) $<

clean:
	rm -rf *.o
	rm -rf prog
