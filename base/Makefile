.DEFAULT_GOAL := nop

HELPER := ../stm32_helper/stm32_helper.py

include ../stm32_helper/helper.mk

.PHONY:     FORCE
build:      crosspoint_bin.h
clean_cube: clean

crosspoint_bin.h: ../mcp_crosspoint/crosspoint.bin
	echo 'static const unsigned char crosspoint_bin[] = {' > crosspoint_bin.h
	xxd -i < ../mcp_crosspoint/crosspoint.bin >> crosspoint_bin.h
	echo '};' >> crosspoint_bin.h

../mcp_crosspoint/crosspoint.bin: FORCE
	$(MAKE) -C ../mcp_crosspoint crosspoint.bin

FORCE:

clean:
	rm -f crosspoint_bin.h

nop:
	echo please specify target
	false
