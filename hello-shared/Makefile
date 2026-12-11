CROSS_COMPILE ?= aarch64-linux-gnu-

CC := $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra -O2
PICFLAGS = -fPIC

LDFLAGS = -Wl,-rpath,'$$ORIGIN'

TARGET = hello
LIBRARY = libmessage.so

all: $(TARGET) $(LIBRARY)

message.o: message.c message.h
	$(CC) $(CFLAGS) $(PICFLAGS) -c message.c -o message.o 

$(LIBRARY): message.o 
	$(CC) -shared -o $(LIBRARY) message.o 

main.o: main.c message.h 
	$(CC) $(CFLAGS) -c main.c -o main.o 

$(TARGET): main.o $(LIBRARY)
	$(CC) -o $(TARGET) main.o -L. -lmessage $(LDFLAGS)

clean:
	rm -f $(TARGET) $(LIBRARY) *.o 

.PHONY: all clean
