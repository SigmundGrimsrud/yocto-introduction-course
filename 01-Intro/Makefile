# Allow overriding the toolchain prefix (e.g., make CROSS_COMPILE=aarch64-linux-gnu-)
CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc
CFLAGS = -Wall -Wextra -g

# Runtime search path so hello finds libmessage.so in its own folder
LDFLAGS = -L. -Wl,-rpath,'$$ORIGIN'
LDLIBS = -lmessage

TARGET = hello
LIB = libmessage.so

all: $(TARGET) $(LIB)

# 1. Compile library source into a position-independent object file
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

# 2. Link the object into a shared library
$(LIB): message.o
	$(CC) -shared -o $(LIB) message.o

# 3. Compile the application object file
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# 4. Link the executable against libmessage.so by library name
$(TARGET): main.o $(LIB)
	$(CC) -o $(TARGET) main.o $(LDFLAGS) $(LDLIBS)

.PHONY: clean
clean:
	rm -f $(TARGET) $(LIB) *.o