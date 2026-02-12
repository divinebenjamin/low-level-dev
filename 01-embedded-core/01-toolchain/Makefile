# Compiler
CC = gcc

# Compiler flags
CFLAGS = -Wall -Wextra -O0 -g

# Source files
SRC = src/main.c

# Object files (derived form Source)
OBJ = $(SRC:.c=.o)

# Output binary
TARGET = src/main

# Default target
.PHONY: all clean

all: $(TARGET)
	@echo "Building executable file..."

# Linking OBJ files into executable
$(TARGET): $(OBJ)
	@echo "Linking Object..."
	$(CC) $(CFLAGS) -o $(TARGET) $(OBJ)

# Compiling C source file into object file
%.o: %.c
	@echo "Creating object..."
	$(CC) $(CFLAGS) -c $< -o $@

# Clean binaries
clean:
	@echo "Cleaning binaries..."
	rm -f $(TARGET) $(OBJ)
