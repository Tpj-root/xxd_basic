# xxd_basic
 xxd - make a hexdump or do the reverse. 
 
 
 
1. Basic syntax


xxd <file>

Example:

xxd sample.bin


Output:
00000000: 4865 6c6c 6f20 576f 726c 6421  Hello World!
00000010: 0a   
 
 
 
00000000  -> Offset (address)
4865      -> Hex bytes
Hello...  -> ASCII representation



2. View only the first 64 bytes

-l = length




xxd -l 64 sample.bin


Example:

xxd -l 128 firmware.bin




3. Skip bytes from the beginning


xxd -s 512 sample.bin

or 


xxd -s 0x200 sample.bin



4. Skip and limit together


xxd -s 0x100 -l 64 sample.bin


Meaning:
Start at offset 0x100
Read 64 bytes




5. Display 8 bytes per line




