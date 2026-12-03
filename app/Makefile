CC = $(CROSS_COMPILE)gcc

ncc-scan: main.c data.c data.h
	$(CC) -O2 -Wall -o ncc-scan main.c data.c

clean:
	rm -f ncc-scan
