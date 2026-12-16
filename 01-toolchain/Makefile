CROSS_COMPILE ?= aarch64-linux-gnu-
CC     := $(CROSS_COMPILE)gcc
CFLAGS := -Wall -O2

all: hello libmessage.so

hello: main.o libmessage.so
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

libmessage.so: message.o
	$(CC) -shared -o $@ $^

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

clean:
	rm -f hello main.o libmessage.so message.o

.PHONY: all clean