CC = gcc
CFLAGS = -Wall -Wextra -g -I./dependencies -I./arp -I./eth -I./ip -DLOG_USE_COLOR
# la flag "-DLOG_USE_COLOR" es para que tenga colorinchis la libreria de logging.


SRCS = arp/arp_client.c arp/arp.c eth/eth.c \
    ip/ipv4.c dependencies/log.c

# Redirect .o files to build/ folder
BUILD_DIR = build
OBJS = $(patsubst %.c, $(BUILD_DIR)/%.o, $(SRCS))

TARGET = arp_client

# Create build subdirectories if they don't exist and compile
$(BUILD_DIR)/%.o: %.c
	mkdir -p $(dir $@)
	$(CC) $(CFLAGS) -c $< -o $@

LDFLAGS = -lrawnet # Para que la libreria rawnet sea visible para el compilador.

$(TARGET): $(OBJS) # Comando de compilacion como tal.
	$(CC) $(OBJS) -o $(TARGET) $(LDFLAGS) 

clean:
	rm -rf $(BUILD_DIR) $(TARGET)