CC := $(CROSS_COMPILE)gcc
CFLAGS ?= -Wall -Wextra -O2
all: hello libmessage.so
hello: main.o libmessage.so
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage
libmessage.so: message.o
	$(CC) -shared -o $@ $^
main.o message.o: message.h
message.o: CFLAGS += -fPIC
clean:
	rm -f hello libmessage.so *.o
.PHONY: all clean
